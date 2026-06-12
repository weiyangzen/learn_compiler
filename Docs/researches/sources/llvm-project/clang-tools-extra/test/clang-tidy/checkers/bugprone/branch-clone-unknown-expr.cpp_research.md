# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/branch-clone-unknown-expr.cpp

## Purpose
Tests branch-clone behavior when the translation unit has unresolved identifiers.

## Important APIs/Data Structures
Uses undeclared condition and function-call identifiers inside an if/else statement. Representative declarations: `int test_unknown_expression() {`.

## Control Flow
The RUN line expects clang-tidy errors. CHECK messages assert compiler diagnostics for each unknown expression rather than branch-clone warnings. The source has 9 lines, 3 CHECK directives, and 0 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Uses `%check_clang_tidy -expect-clang-tidy-error` so the test intentionally succeeds with diagnostics. RUN lines: `RUN: %check_clang_tidy -expect-clang-tidy-error %s bugprone-branch-clone %t`

## Integration Points
Ensures the checker coexists with Clang semantic errors without crashing or masking diagnostics. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Incomplete ASTs can lack expression identity information; the checker must tolerate invalid nodes.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 3 total CHECK lines.
