# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/branch-clone-macro-crash.c

## Purpose
Regression test for branch-clone diagnostics inside a C macro expansion.

## Important APIs/Data Structures
Defines a macro that declares a temporary and emits an if/else-if chain with repeated assignment body. Key macros include `#define a(b, c)    \`. Representative declarations: `int x = 0;`; `int y = 1;`; `void f(void) {`.

## Control Flow
Function `f` expands the macro and expects a repeated-branch-body warning without crashing on macro source locations. The source has 14 lines, 1 CHECK directives, and 1 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained C `%check_clang_tidy` test. RUN lines: `RUN: %check_clang_tidy %s bugprone-branch-clone %t`

## Integration Points
Protects the branch-clone checker's macro handling path. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Macro expansions combine multiple source ranges; diagnostics must be stable even when fix-its are impossible.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 1 total CHECK lines.
