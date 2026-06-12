# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/assignment-in-selection-statement.c

## Purpose
Tests `bugprone-assignment-in-selection-statement` for C code across if, loops, ternary, and logical operands.

## Important APIs/Data Structures
Uses assignments inside `if`, `while`, `do while`, `for`, conditional operators, logical operators, comma expressions, function calls, arrays, and negative examples. Representative declarations: `void test_if(int a, int b, int c, int d) {`; `void test_while(int a, int b, int c) {`; `void test_do(int a, int b, int c) {`; `void test_for(int a, int b, int c) {`; `void test_conditional(int a, int b, int c, int d) {`.

## Control Flow
The test groups diagnostics by control-flow construct and then adds miscellaneous nested cases with multiple expected warnings before listing no-warning forms such as explicit comparisons and casts. The source has 131 lines, 37 CHECK directives, and 37 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained C `%check_clang_tidy` test. RUN lines: `RUN: %check_clang_tidy %s bugprone-assignment-in-selection-statement %t`

## Integration Points
Defines C-language behavior for the broader assignment-in-selection checker and its warning wording by construct type. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Nested expressions may contain multiple assignments; diagnostic locations must be precise and avoid intentional assignment idioms.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 37 total CHECK lines.
