# Research: sources/linux/tools/testing/selftests/watchdog/Makefile

## Purpose
This Makefile registers the watchdog selftest utility with kselftest.

## Important APIs/Data Structures
The only local kselftest variable is `TEST_GEN_PROGS := watchdog-test`, which asks `../lib.mk` to compile the C source into a generated test program.

## Control Flow
The file declares the generated program and includes the shared selftest Makefile. Build rules, install behavior, clean behavior, and output directory handling come from `../lib.mk`.

## Dependencies
It depends on the common kselftest build infrastructure and `watchdog-test.c`.

## Integration Points
The generated `watchdog-test` binary is consumed by selftest runners or by a human invoking it with watchdog device options.

## Risks
There is no custom gating for root privileges or watchdog device availability at build time; those are runtime concerns handled by the C program.

## Test/Build Signals
Build success is signaled by creation of `watchdog-test` in the kselftest output area. Runtime pass/fail is manual or command-output based rather than a kselftest harness plan.
