# Research: sources/llvm-project/clang-tools-extra/clangd/TidyFastChecks.py

## Purpose
`TidyFastChecks.py` regenerates the fast/slow clang-tidy check table used by clangd. It benchmarks individual tidy checks using `clangd --check --check-tidy-time` and emits the X-macro include fragment.

## Important APIs/data structures
The command-line API accepts `--target`, `--source`, `--clangd`, `--checks`, and `--verbose`. Constants `FAST_THRESHOLD` and `SLOW_THRESHOLD` define hysteresis boundaries, while `read_old_fast()` and `measure()` are the main helpers.

## Control flow
The script optionally preprocesses the old target to recover previously fast checks, runs clangd against the benchmark source, parses timing lines of the form `check = percent%`, applies hysteresis, and writes `FAST(...)` or `SLOW(...)` lines to the target.

## Dependencies
It depends on Python 3, `cpp`, an optimized no-asserts tidy-enabled clangd binary, a source file suitable for timing, and clangd's `--check-tidy-time` stderr format.

## Integration points
Maintainers run it from the llvm-project checkout to refresh `TidyFastChecks.inc`, which is then included by `TidyProvider.cpp` for runtime classification.

## Risks
Measurements are not deterministic or hermetic. Regex parsing depends on clangd output text, and missing old target data removes hysteresis. Running against a slow debug/asserts build can misclassify checks.

## Test/build signals
Success is a regenerated target containing the header comment, `FAST`/`SLOW` fallback definitions, check entries, and trailing `#undef`s. Stderr logs old fast checks and per-check decisions.
