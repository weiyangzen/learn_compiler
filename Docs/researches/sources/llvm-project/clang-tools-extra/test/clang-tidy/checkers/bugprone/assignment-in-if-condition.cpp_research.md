# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/assignment-in-if-condition.cpp

## Purpose
Tests `bugprone-assignment-in-if-condition`, warning when assignments appear directly in `if` conditions.

## Important APIs/Data Structures
Uses plain assignments, nested parentheses, logical expressions, overloaded assignment/bool conversion, lambdas, templates, and negative examples with explicit comparisons or casts. Representative declarations: `void f(int arg) {`; `int f = 3;`; `void f1(int arg) {`; `void f2(int arg) {`; `void f3(int arg) {`.

## Control Flow
The file builds from simple assignment conditions to compound boolean contexts and user-defined types, then records cases that should not warn because the assignment is deliberately converted or not the condition itself. The source has 120 lines, 8 CHECK directives, and 8 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained `%check_clang_tidy` test. RUN lines: `RUN: %check_clang_tidy %s bugprone-assignment-in-if-condition %t`

## Integration Points
Provides the baseline for the narrower if-condition assignment checker. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Parentheses and overloaded operators can obscure whether the programmer intended assignment. The checker must not duplicate broader selection-statement diagnostics.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 8 total CHECK lines.
