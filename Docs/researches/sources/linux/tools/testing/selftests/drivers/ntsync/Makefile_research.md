# Research: sources/linux/tools/testing/selftests/drivers/ntsync/Makefile

## Purpose
Build metadata for the ntsync synchronization primitive selftest.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS := ntsync`, adds kernel header includes, links with `-lpthread`, and includes `../../lib.mk`.

## Control Flow
The kselftest build compiles `ntsync.c` into the generated test binary and links pthreads for wait/wakeup stress and threaded tests.

## Dependencies
Requires exported kernel headers including `linux/ntsync.h`, pthreads, and the kselftest harness.

## Integration Points
Registers the ntsync C harness in the drivers selftest tree.

## Risks
Header/library mismatch will break compilation; the SPDX identifier line has unusual capitalization but does not affect make behavior.

## Test/Build Signals
Successful build produces `ntsync`; runtime results come from the harness in `ntsync.c`.
