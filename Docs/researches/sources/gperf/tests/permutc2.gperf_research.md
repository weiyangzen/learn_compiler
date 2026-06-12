# Research: sources/gperf/tests/permutc2.gperf

## Purpose

This fixture tests a permutation-heavy, case-insensitive hash search scenario. It exists to force gperf to exercise its `--ignore-case` behavior on a tiny but adversarial input.

## Important APIs/data structures

There are no custom structs here; the important payload is the carefully chosen key set together with the explanatory prologue about `alpha_inc` changing from `1` to `3` under case-insensitive matching.

## Control flow

`Makefile.in` runs `gperf -m5 --ignore-case` on the file during `check-test` and diffs the emitted source against `permutc2.exp`.

## Dependencies

It depends on gperf's case-folding and permutation heuristics and on the expected output file that captures the historical codegen result.

## Integration points

It extends the simpler `permut2.gperf` and `permut3.gperf` cases by adding case insensitivity as another stress axis.

## Risks

The corpus is tiny but highly tuned, so character edits can invalidate the entire test intent. Non-letter entries like `x{` and `[w` also make locale-dependent assumptions worth treating carefully.

## Test/build signals

The active signal is `permutc2.out` matching `permutc2.exp` in `make check-test`.
