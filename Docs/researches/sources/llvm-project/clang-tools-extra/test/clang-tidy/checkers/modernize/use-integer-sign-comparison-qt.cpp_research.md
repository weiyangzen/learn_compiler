# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-integer-sign-comparison-qt.cpp

## Purpose
This test validates `modernize-use-integer-sign-comparison` with Qt support enabled, replacing mixed signed/unsigned comparisons with `q20::cmp_*` helpers.

## Important APIs/Data Structures
Fixtures include scalar variables, arrays, casts, ternary and loop comparisons, template functions that should not warn, enum and bool negatives, and macro-based comparison expressions.

## Control Flow
The `RUN` command uses C++17 and sets `EnableQtSupport: true`. Expected fixes include insertion of `<QtCore/q20utility.h>` and rewrites such as `q20::cmp_equal`, `q20::cmp_less`, and related comparison helpers.

## Dependencies
It depends on the clang-tidy harness, Qt-support option wiring, and Clang type classification for signedness after casts and macro expansion.

## Integration Points
The file verifies the same matcher behavior as the standard version but with Qt helper names and Qt header insertion.

## Risks
Risks include adding the wrong include, choosing `std::cmp_*` instead of `q20::cmp_*`, warning on dependent templates, or rewriting comparisons where signedness is not the relevant hazard.

## Test/Build Signals
Passing requires the Qt include fix, expected diagnostics for mixed signedness, correct helper selection for each operator, and no diagnostics for template-dependent or safe comparisons.
