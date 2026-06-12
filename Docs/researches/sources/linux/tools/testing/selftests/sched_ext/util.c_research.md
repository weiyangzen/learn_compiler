# Research: sources/linux/tools/testing/selftests/sched_ext/util.c

## Purpose
Provides small file I/O helpers for sched_ext selftests that need to read or write numeric sysfs/debugfs values.

## Important APIs/Data Structures
Implements `file_read_long()` and `file_write_long()` declared in `util.h`.

## Control Flow
`file_read_long()` opens a path, scans a long integer, closes the file, and returns the value or error. `file_write_long()` opens a path writable, writes a decimal long, closes it, and returns status.

## Dependencies
Depends on standard C stdio/file APIs and errno conventions.

## Integration Points
Used by sched_ext tests such as bandwidth or hotplug-related checks that interact with kernel control files.

## Risks
Simple parsing accepts only the first long and gives limited diagnostics. Callers must interpret negative return values carefully if valid data could be negative.

## Test/Build Signals
Build signal is linkage into `runner`; runtime signals are helper return values consumed by specific tests.
