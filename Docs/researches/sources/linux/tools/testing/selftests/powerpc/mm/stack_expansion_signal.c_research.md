# Research: sources/linux/tools/testing/selftests/powerpc/mm/stack_expansion_signal.c

## Purpose
Verifies that signal delivery can expand the user stack correctly when handlers run near stack limits.

## Important APIs/Data Structures
Defines `sigusr1_handler()`, `consume_stack()`, `child()`, `test_one_size()`, `test()`, and `main()` with size macros for stack consumption.

## Control Flow
Child processes consume stack to selected depths, receive `SIGUSR1`, execute a handler that uses stack space, and exit with status indicating whether expansion and return succeeded.

## Dependencies
Uses signal, fork/process APIs, `../pmu/lib.h` for auxiliary helpers, and `utils.h`.

## Integration Points
Complements load/store stack expansion testing by exercising the kernel signal-frame path.

## Risks
Results depend on stack rlimits and current kernel guard behavior. Signal handler stack use must remain controlled to distinguish expected expansion from overflow.

## Test/Build Signals
Runtime pass means signal delivery and handler execution succeeded at the tested stack depths or failed only in expected cases.
