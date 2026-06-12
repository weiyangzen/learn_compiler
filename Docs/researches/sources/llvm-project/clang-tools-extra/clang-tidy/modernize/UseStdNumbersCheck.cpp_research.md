# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdNumbersCheck.cpp

## Purpose
Implements replacement of recognized mathematical literals and formulas with C++20 `std::numbers` constants.

## Important APIs/Data Structures
Important pieces are custom matchers `near`, `hasCanonicalTypeUnqualified`, `isArithmetic`, `isFloating`, `anyOfExhaustive`, and the `MatchBuilder` struct, which builds matchers for e, pi, logarithms, square roots, inverse constants, egamma, and phi.

## Control Flow
The constructor parses `DiffThreshold`; `registerMatchers` installs exhaustive constant matchers for float/double/long double expressions; `check` selects formula matches first, otherwise picks the closest literal match and emits a replacement plus `<numbers>` include.

## Dependencies
Depends on clang AST matchers, `Lexer` for macro-range handling, `IncludeInserter`, LLVM numeric constants, sorting helpers, and format utilities.

## Integration Points
Integrated as a C++20 modernize check with configurable include style and literal tolerance.

## Risks
Risks include false positives from loose thresholds, incomplete macro coverage, formulas hidden behind variables not modeled by matchers, and precision differences between float, double, and long double replacements.

## Test/Build Signals
Build signal is use of `llvm::numbers` and C++20 gating. Tests should cover every constant, formulas, const variable references, macro whole-range checks, invalid `DiffThreshold`, and typed `_v<T>` replacements.
