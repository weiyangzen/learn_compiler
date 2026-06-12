# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/bad-signal-to-kill-thread-sigterm-not-a-literal.cpp

## Purpose
Regression test that `bugprone-bad-signal-to-kill-thread` does not crash when `SIGTERM` is a non-literal cast expression.

## Important APIs/Data Structures
Defines `SIGTERM` as `((unsigned)15)`, mocks `pthread_t`, and declares `pthread_kill`. Key macros include `#define SIGTERM ((unsigned)15) // no-crash`. Representative declarations: `using pthread_t = int;`; `int pthread_kill(pthread_t thread, int sig);`; `int func() {`.

## Control Flow
The only function calls `pthread_kill` with signal 0; the RUN line pipes clang-tidy output to `count 0`, expecting no diagnostics. The source has 10 lines, 0 CHECK directives, and 0 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Uses direct `clang-tidy` invocation rather than `%check_clang_tidy` to assert zero output. RUN lines: `RUN: clang-tidy %s --checks=-*,bugprone-bad-signal-to-kill-thread -- | count 0`

## Integration Points
Protects macro-value evaluation in the bad-signal checker. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
If the checker assumes SIGTERM is an integer literal, it can crash or incorrectly diagnose unrelated calls.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. No CHECK lines are present in this fixture; absence of diagnostics is tested by consumers or by zero-output RUN commands.
