# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/math-missing-parentheses.cpp

## Purpose
Validates `readability-math-missing-parentheses`, which asks for explicit parentheses when mixed-precedence arithmetic or bitwise operators could be misread.

## Important APIs/Data Structures
Uses expression statements, assignment, function-call arguments, macros for operators, and helper macro `FUN(ARG)`. Operators covered include `*`, `/`, `+`, `-`, `&`, `|`, and `^`.

## Control Flow
The file presents expressions where precedence should trigger a warning and fix, then cases where existing grouping, macro spelling, or safe operator combinations should not be rewritten.

## Dependencies
Depends on clang expression parsing, operator precedence modeling, macro source-range checks, and `%check_clang_tidy` fix verification.

## Integration Points
Bridges readability diagnostics with precise insertion of parentheses around subexpressions, exercising both diagnostics and automated fixes.

## Risks
Parentheses insertion can change formatting or even semantics if source ranges are chosen incorrectly around macros and nested operators. False positives can also make code noisier.

## Test/Build Signals
Passing requires 33 expected warnings and 18 fix lines.
