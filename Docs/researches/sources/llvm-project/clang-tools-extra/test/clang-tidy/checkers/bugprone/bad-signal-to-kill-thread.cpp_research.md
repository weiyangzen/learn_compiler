# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/bad-signal-to-kill-thread.cpp

## Purpose
Tests `bugprone-bad-signal-to-kill-thread`, warning when `pthread_kill` is used with `SIGTERM` to terminate a thread.

## Important APIs/Data Structures
Defines `SIGTERM`, `SIGINT`, pthread typedefs, `pthread_create`, `pthread_kill`, and `pthread_cancel` declarations. Key macros include `#define SIGTERM 15`, `#define SIGINT 2`. Representative declarations: `using pthread_t = int;`; `using pthread_attr_t = int;`; `int pthread_create(pthread_t *thread, const pthread_attr_t *attr,`; `void *(*start_routine)(void *), void *arg);`; `int pthread_kill(pthread_t thread, int sig);`.

## Control Flow
The test creates a thread, warns on `pthread_kill(thread, SIGTERM)`, accepts `pthread_cancel` and `SIGINT`, and also warns on the numeric signal value matching SIGTERM. The source has 38 lines, 2 CHECK directives, and 2 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained `%check_clang_tidy` test with pthread declarations mocked locally. RUN lines: `RUN: %check_clang_tidy %s bugprone-bad-signal-to-kill-thread %t`

## Integration Points
Validates CERT-style bugprone guidance around thread termination signals. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
The check depends on resolving the SIGTERM value; macro forms and missing definitions are tested separately to avoid crashes.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 2 total CHECK lines.
