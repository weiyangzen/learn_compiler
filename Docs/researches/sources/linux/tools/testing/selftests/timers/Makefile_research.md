# Research: sources/linux/tools/testing/selftests/timers/Makefile

## Purpose
Defines core timer selftest binaries, destructive extended tests, and runtime settings file.

## Important APIs/Data Structures
Adds optimization/wall flags, links `-lrt -lpthread -lm`, lists timer programs in `TEST_GEN_PROGS`, marks destructive tests in `TEST_GEN_PROGS_EXTENDED`, and ships `settings` via `TEST_FILES`.

## Control Flow
The kselftest build compiles normal timing tests by default and leaves clock-modifying tests in the extended bucket.

## Dependencies
Depends on the common selftest top source include path, realtime/pthread/math libraries, and timer-related kernel APIs.

## Integration Points
Integrates this work item with adjacent timer tests not listed here, because the Makefile target list includes the full timer suite.

## Risks
Some tests alter system time or NTP state; keeping destructive tests extended is critical for normal CI safety.

## Test/Build Signals
Build signal is successful compilation through `../lib.mk`; runtime signals are per-program kselftest pass/fail/skip exits.
