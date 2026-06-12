# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-memset-usage.cpp

## Purpose
This fixture tests `bugprone-suspicious-memset-usage`, covering character `'0'` fill values, fill values outside the unsigned-char range, zero-size arguments, swapped argument fix-its, macros, templates, and overload robustness.

## Important APIs/Data Structures
The file declares global and `std::memset`, template function `mtempl`, `foo`, macros `M_CHAR_ZERO`, `M_OUTSIDE_RANGE`, and `M_ZERO_LENGTH`, plus an unrelated one-argument `memset` in `NoCrash`.

## Control Flow
`mtempl` and `foo` call `memset` with suspicious and valid argument combinations. Macro invocations verify diagnostic placement through expansions, and `NoCrash` ensures unrelated overloads do not break matching.

## Dependencies
The RUN line uses `%check_clang_tidy %s bugprone-suspicious-memset-usage %t`. FileCheck validates both warnings and fix-it output.

## Integration Points
It tests call matching for global and namespace-qualified functions, integer constant evaluation, template substitution, macro expansion, and fix-it generation for argument swaps or fill replacement.

## Risks
The checker must avoid warning for intentional byte fills and must not assume every function named `memset` has the C library signature. Fix-its in macro contexts are especially risky.

## Test/Build Signals
Passing means expected warnings and replacements are stable for direct, templated, and macro-expanded `memset` calls.
