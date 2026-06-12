# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/bad-signal-to-kill-thread-undef-sigterm.cpp

## Purpose
Regression test that the bad-signal checker tolerates `SIGTERM` being undefined before analysis.

## Important APIs/Data Structures
Defines and immediately `#undef`s `SIGTERM`, then mocks pthread types and `pthread_kill`. Key macros include `#define SIGTERM 15`. Representative declarations: `using pthread_t = int;`; `int pthread_kill(pthread_t thread, int sig);`; `int func() {`.

## Control Flow
The function calls `pthread_kill` with signal 0 and the test expects zero clang-tidy output. The source has 11 lines, 0 CHECK directives, and 0 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Direct `clang-tidy` run with `count 0`. RUN lines: `RUN: clang-tidy %s --checks=-*,bugprone-bad-signal-to-kill-thread -- | count 0`

## Integration Points
Ensures missing macro definitions do not break the checker. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Absent macro values can make numeric-signal matching impossible; the checker must fail closed without crashing.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. No CHECK lines are present in this fixture; absence of diagnostics is tested by consumers or by zero-output RUN commands.
