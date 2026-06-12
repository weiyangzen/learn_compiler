# Research: sources/linux/tools/testing/selftests/sched_ext/util.h

## Purpose
Declares shared numeric file I/O helpers for sched_ext selftests.

## Important APIs/Data Structures
Exports `long file_read_long(const char *path)` and `int file_write_long(const char *path, long val)` under an include guard.

## Control Flow
There is no runtime flow in the header; it provides prototypes for `util.c`.

## Dependencies
Depends on C compilation and inclusion by tests needing these helpers.

## Integration Points
Integrates `util.c` with sched_ext test sources through a stable local header.

## Risks
Prototype changes require all callers and the implementation to stay synchronized.

## Test/Build Signals
Build signal is successful compilation of callers and `util.c`.
