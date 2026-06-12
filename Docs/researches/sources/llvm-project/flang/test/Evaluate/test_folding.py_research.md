# Research: sources/llvm-project/flang/test/Evaluate/test_folding.py

## Purpose
Runs folding regression checks by compiling a Fortran source with `-fdebug-dump-symbols` and verifying `test_` parameters fold to true while expected warnings match annotations.

## Important APIs/Data Structures
Functions `check_args`, `set_source`, and `set_executable` validate inputs. The main data streams are compiler stdout symbol dumps, stderr diagnostics, `!WARN:` annotations, and unified diffs.

## Control Flow
The script/config validates inputs, sets up paths and substitutions, then performs line-oriented processing or lit configuration. Failures are reported with explicit messages and nonzero process status so lit can surface them.

## Dependencies
Depends on Python standard library modules and lit/LLVM testing helpers where applicable. Test scripts depend on a built Flang frontend path and temporary directories for generated output.

## Integration Points
Integrated into lit `RUN:` lines or lit suite startup. These files define how regression tests invoke Flang tools and compare compiler output to source annotations.

## Risks
Risks include regex drift as diagnostics or MLIR text change, path handling differences in standalone builds, and brittle whitespace/comment normalization in expected-output comparisons.

## Test/Build Signals
Signals are lit startup without configuration errors and tests producing `PASS`/`FAIL` consistently. For scripts, focused smoke checks use a known annotated source and a built `%flang_fc1`.
