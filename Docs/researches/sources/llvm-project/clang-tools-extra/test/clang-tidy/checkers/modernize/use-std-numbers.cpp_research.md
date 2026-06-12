# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-numbers.cpp

## Purpose
This large regression test validates `modernize-use-std-numbers`, replacing recognized mathematical constants and formulas with C++20 `std::numbers` constants.

## Important APIs/Data Structures
The file includes local math-like declarations under `bar`, type aliases for floating types, macros such as `MY_PI` and `INV_SQRT3`, sink functions, and many literal/formula examples for `pi`, `e`, `phi`, `sqrt2`, `inv_pi`, `log2e`, and typed `_v<T>` constants.

## Control Flow
The check runs twice in C++20-or-later mode: default threshold and a relaxed `DiffThreshold: 0.01` mode. `CHECK-MESSAGES-ALL` and `CHECK-MESSAGES-IMPRECISE` separate precise from threshold-dependent replacements.

## Dependencies
It depends on C++20 `<numbers>` insertion, floating-literal comparison against known constants, expression recognition for simple formulas, macro handling, and FileCheck suffixes.

## Integration Points
The file exercises include insertion, constant selection, typed constant selection, macro-origin diagnostics, formula normalization, and threshold configuration.

## Risks
Numerical modernization is precision-sensitive. False positives on approximate literals or formulas can change values; false negatives miss intended modernization. Type selection also matters for `float`, `double`, `long double`, aliases, and integer contexts.

## Test/Build Signals
Passing requires `<numbers>` insertion, expected exact and threshold-dependent warnings, correct replacement constant names, and preserved negative examples where formulas or precision do not qualify.
