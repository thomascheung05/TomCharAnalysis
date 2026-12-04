# Bug report: missing-value (-999) infilling corrupts records in the R package

**Component:** `CharAnalysis_2_0_R/R/char_pretreatment.R` (`char_pretreatment()`, missing-value screening)
**Package version:** CharAnalysis (R) 2.0.3
**Severity:** High. Output is silently wrong; the only sign is a vague `cbind` warning.
**Status:** Fixed (one-line change, see below)
**MATLAB version:** Not affected

---

## Summary

The R pretreatment step finds runs of missing samples (rows with
`CharVol <= 0`, i.e. `-999`) and fills each run with values interpolated
linearly from the samples above and below it. When the **first** run of
missing samples is a **single row**, the code records the end of the last run
twice. The start and end lists then have different lengths, and R's `cbind()`
recycles the shorter one. The result is an extra bogus "gap" that runs from the
first missing row to the last missing row. Interpolating across it overwrites
**every real sample in between** with a straight line.

Datasets sampled every other cm, with a `-999` row at each unsampled depth as
the User's Guide asks, hit this every time.

## Root cause

Original code (`char_pretreatment.R`):

```r
missing_idx <- which(char_data[, 5L] <= 0)
n_missing   <- length(missing_idx)
...
diff_idx <- c(99L, diff(missing_idx))
start_in <- missing_idx[diff_idx > 1L]

diff_end <- diff(missing_idx)
end_in   <- c(missing_idx[diff_end > 1L], missing_idx[n_missing])   # <-- bug

gap_in <- cbind(start_in, end_in)
```

`diff_end` has length `n_missing - 1`, but it is used as a logical index into
`missing_idx`, which has length `n_missing`. R does not raise an error here:
it **recycles** the shorter logical vector. The last element of `missing_idx`
is therefore selected whenever `diff_end[1]` is `TRUE`, that is, whenever the
first gap is a single row. The last index is then appended again explicitly, so
it appears twice.

MATLAB handles the same idiom (`missingValues(diff(missingValues) > 1)`)
differently: an out-of-range position in a shorter logical index counts as
false. So MATLAB's `CharPretreatment.m` is correct, and the bug came in during
the port to R.

## Minimal reproduction

```r
missing_idx <- c(2L, 4L, 5L, 8L)          # rows with -999; first gap is a single row
n_missing   <- length(missing_idx)
start_in    <- missing_idx[c(99L, diff(missing_idx)) > 1L]
diff_end    <- diff(missing_idx)

end_old <- c(missing_idx[diff_end > 1L], missing_idx[n_missing])
end_new <- c(missing_idx[which(diff_end > 1L)], missing_idx[n_missing])

start_in   # 2 4 8
end_old    # 2 5 8 8   <- 4 ends for 3 starts
end_new    # 2 5 8
cbind(start_in, end_old)   # warning; 4th row is (2, 8): a bogus gap spanning rows 2-8
```

With `end_old`, the infilling loop interpolates over rows 2–8 as one gap. Real
data in rows 3, 6 and 7 are overwritten.

## Fix

```r
# which() is required: indexing missing_idx (length n) with a length n-1
# logical would recycle it and duplicate the final gap end.
end_in   <- c(missing_idx[which(diff_end > 1L)], missing_idx[n_missing])
```

`which()` converts the logical vector to integer positions, so nothing is
recycled and each gap gets exactly one start and one end.

## Effect on a real dataset (LRG01)

LRG01 is sampled every other cm: 104 rows, 52 of them `-999`. The first missing
row is row 2, on its own.

| | Before fix | After fix |
|---|---|---|
| Pretreatment message | "42 gap(s) totalling 196 cm and 2764 years" (record is only 1564 yr) | gaps reported correctly; no `cbind` warning |
| Gap rows (start, end) | 41 starts / 42 ends; bogus gap rows 2–103 | 41 starts / 41 ends |
| Interpolated CHAR, max (pieces cm⁻² yr⁻¹) | ~0.2 (rows 2–103 overwritten by a straight line) | ~5.3 |
| Peaks identified (final threshold) | 1 (278 yr BP) | 6 (170, 206, 242, 287, 1025, 1394 yr BP) |
| Mean signal-to-noise index | 1.32 | 5.26 |

Settings: one zone (−64 to 1500 yr BP), automatic resampling interval (9 yr),
300-yr moving median background, local Gaussian-mixture threshold at 0.99.

## Regression check

None of the bundled reference datasets (CO, CH10, SI17, RA07) trigger the bug.
The full pipeline gives the same summary comparison against the MATLAB v2.0
reference outputs with and without the fix (same peak counts, same differences).
CO still gives 39 peaks, matching the saved R reference
(`tests/CO_R_charResults.csv`) and the R-vs-MATLAB validation report.

The scripts in `CharAnalysis_2_0_R/tests/` could not be used for this check.
They `source()` files that no longer exist under those names (e.g.
`CharPretreatment.R`, `CharSmooth.R`) and fail before running any tests.

## Suggested follow-ups

- Add a regression test with an every-other-cm dataset (a single `-999` row as
  the first gap), checking that `nrow(gap_in)` equals the number of runs and
  that non-missing rows are unchanged after infilling.
- Update the `tests/test_phase*.R` scripts to the current file names, or move
  them to `testthat` using `pkgload::load_all()`.
