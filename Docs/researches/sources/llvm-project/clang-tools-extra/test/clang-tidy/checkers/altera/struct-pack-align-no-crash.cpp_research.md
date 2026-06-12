# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/altera/struct-pack-align-no-crash.cpp

## Purpose
Regression test for `altera-struct-pack-align` on a minimal construct that should not crash or emit layout diagnostics.

## Important APIs/Data Structures
Uses a small struct or declaration shape chosen for parser/checker robustness rather than normal warnings. Representative declarations: `struct A;`; `struct B {`.

## Control Flow
The checker runs over the file and the absence of expected CHECK diagnostics means success is no warning and no crash. The source has 7 lines, 1 CHECK directives, and 0 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained `%check_clang_tidy` run for the Altera struct layout checker. RUN lines: `RUN: %check_clang_tidy -expect-clang-tidy-error %s altera-struct-pack-align %t -- -header-filter=.*`

## Integration Points
Keeps the struct-pack-align checker stable on edge declarations. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Because this is a no-crash test, failures may appear as unexpected diagnostics or process errors rather than CHECK mismatches.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 1 total CHECK lines.
