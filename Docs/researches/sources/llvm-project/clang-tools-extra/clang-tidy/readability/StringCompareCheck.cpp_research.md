# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/StringCompareCheck.cpp

## Purpose
Implements detection of `string.compare(...)` used for equality or inequality checks and recommends `==` or `!=` style string operators.

## Important APIs/Data Structures
Default `StringLikeClasses` are `::std::basic_string` and `::std::basic_string_view`. The matcher binds `str1` member expression, `str2` argument, `compare`, `zero`, and two match forms.

## Control Flow
The constructor parses string-like classes and `storeOptions` serializes them. `registerMatchers` returns early for an empty list, then matches `compare` cast to bool and binary `compare(...) == 0` or `!= 0`. `check` emits a diagnostic for bool-cast cases without fix-it, and for binary comparisons replaces the zero literal with the RHS string and the compare call with the receiver, inserting `*` for arrow receivers.

## Dependencies
Uses option utilities, AST context/matchers, tooling fix-it helpers, and `StringRef`.

## Integration Points
Registered as `readability-string-compare`; header declares C++ support.

## Risks
Only single-argument `compare` calls are matched. Bool-cast cases lack fix-its. Arrow receivers require insertion to preserve object comparison.

## Test/Build Signals
Tests should cover `compare` in bool contexts, `== 0`, `!= 0`, arrow and dot receivers, string_view, custom string-like class options, and empty option behavior.
