# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/branch-clone-if-constexpr-template.cpp

## Purpose
Tests `bugprone-branch-clone` for `if constexpr` chains in templates and non-template functions.

## Important APIs/Data Structures
Uses templated functions, `if constexpr`, non-template constexpr conditions, and repeated calls to `handle`. Representative declarations: `void handle(int);`; `template <unsigned Index>`; `void shouldFail() {`; `void shouldPass() {`; `void shouldFailNonTemplate() {`.

## Control Flow
The failing functions repeat `handle(0)` in separated branches and expect diagnostics. Passing functions use distinct branch bodies. The `run` function instantiates template cases to exercise instantiated AST behavior. The source has 58 lines, 2 CHECK directives, and 2 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Requires C++17-or-later `%check_clang_tidy`. RUN lines: `RUN: %check_clang_tidy -std=c++17-or-later %s bugprone-branch-clone %t`

## Integration Points
Ensures branch-clone works on constexpr control-flow without being confused by discarded branches or template instantiation. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Diagnostics can duplicate across template instantiations or disappear if only instantiated/discarded branches are inspected.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 2 total CHECK lines.
