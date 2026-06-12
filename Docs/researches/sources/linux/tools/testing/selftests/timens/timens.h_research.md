# Research: sources/linux/tools/testing/selftests/timens/timens.h

## Purpose
Shared utility header for time namespace selftests.

## Important APIs/Data Structures
Provides config flags for POSIX/alarm timers, `check_supported_timers`, `check_skip`, `unshare_timens`, `_settime`, `_gettime`, and `nscheck` inline helpers.

## Control Flow
Tests include this header, check kernel support, unshare `CLONE_NEWTIME`, write offsets through `/proc/self/timens_offsets`, read clocks through libc or raw syscall, and verify they are running in a suitable namespace context.

## Dependencies
Depends on Linux namespace APIs, `/proc/self/timens_offsets`, clock syscalls, and kselftest skip/fail helpers.

## Integration Points
Central integration point for all timens C files in this work item; it standardizes namespace setup and skip decisions.

## Risks
Because it is a header of static inline functions, behavior is compiled into each test. Any change affects the whole timens suite and can alter skip/fail classification.

## Test/Build Signals
Build signal is successful compilation of all including tests; runtime signal is consistent skip/pass behavior across supported clocks.
