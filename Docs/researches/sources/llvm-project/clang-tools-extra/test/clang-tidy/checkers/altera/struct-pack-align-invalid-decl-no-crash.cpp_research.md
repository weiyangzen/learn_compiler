# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/altera/struct-pack-align-invalid-decl-no-crash.cpp

## Purpose
Regression test for `altera-struct-pack-align` on an invalid/incomplete declaration that previously risked a crash.

## Important APIs/Data Structures
Contains a deliberately malformed or edge-case struct declaration rather than normal API usage. Representative declarations: `struct Foo {`.

## Control Flow
The file is tiny: it invokes the checker and relies on successful completion with no crash as the test signal. The source has 6 lines, 1 CHECK directives, and 0 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained `%check_clang_tidy` run for the Altera struct layout checker. RUN lines: `RUN: %check_clang_tidy -expect-clang-tidy-error %s altera-struct-pack-align %t -- -header-filter=.*`

## Integration Points
Protects the checker against invalid AST nodes produced by bad declarations. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Crash-only tests can regress silently if the invalid form stops being parsed the same way, so the RUN line is the main signal.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 1 total CHECK lines.
