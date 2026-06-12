# Research: sources/linux/tools/testing/selftests/perf_events/Makefile

## Purpose
Builds the perf events selftest binaries in this directory.

## Important APIs/Data Structures
Adds `-Wl,-no-as-needed -Wall $(KHDR_INCLUDES)` to `CFLAGS`, links with `-lpthread`, and declares `TEST_GEN_PROGS := sigtrap_threads remove_on_exec watermark_signal mmap`.

## Control Flow
The generic kselftest `lib.mk` builds the four C programs.

## Dependencies
Depends on kernel UAPI headers, pthread support, the perf-event syscall surface, and the kselftest framework.

## Integration Points
Registers perf signal, inheritance, watermark, and mmap behavior tests with kselftest.

## Risks
Runtime availability depends on `perf_event_paranoid`, event source permissions, hardware breakpoint support, and kernel config. The Makefile itself does not encode skips; each test handles them.

## Test/Build Signals
Build success produces `sigtrap_threads`, `remove_on_exec`, `watermark_signal`, and `mmap`; runtime output is kselftest harness TAP.
