# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/chained-comparison-ignore-macros.cpp

## Purpose
This file tests the `IgnoreMacros` option of `bugprone-chained-comparison`, ensuring macro-originated chained comparisons are suppressed while non-macro operator tokens can still be diagnosed.

## Important APIs/Data Structures
Macros include `CHAINED_COMPARE`, `NESTED_LESS`, `NESTED_CHAIN`, `LESS_OP`, `PARTIAL_LESS`, and `LONG_CHAIN_MACRO`. Small functions invoke these macros in assignment and `if` contexts.

## Control Flow
There is no significant runtime flow. The control surface is whether the problematic comparison chain originates entirely or partly from macro expansion.

## Dependencies
The test uses `%check_clang_tidy`, C++98-or-later mode, and `-Wno-error=parentheses`.

## Integration Points
It integrates with clang-tidy option parsing and source-location classification for macro expansions versus file-spelled operators.

## Risks
The central risk is false negatives or positives around partial macro expansion. `LESS_OP` remains expected to warn because the expression is file-spelled around macro operator tokens.

## Test/Build Signals
The `RUN` line configures `bugprone-chained-comparison.IgnoreMacros: true`. Only the `operator_macro_test` warning is expected.
