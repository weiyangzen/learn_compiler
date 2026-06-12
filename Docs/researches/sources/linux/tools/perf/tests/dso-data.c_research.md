# Research: sources/linux/tools/perf/tests/dso-data.c

## Purpose
This file tests DSO data reading, DSO data cache behavior, and file descriptor reopening under low fd limits.

## Important APIs and Data Structures
Temporary DSO files contain repeating byte patterns. `offsets` describes expected reads near cache boundaries. The tests use `dso__new`, `dsos__add`, `dso__data_get_fd`, `dso__data_read_offset`, `dso__data_close`, `reset_fd_limit`, and `dso__data(dso)->fd`.

## Control flow
The read test creates one file-backed DSO, validates repeated offset reads and a large cross-cache read. The cache test creates many DSOs, lowers fd limits, opens DSOs until the cache must close older fds, and checks no fd leaks. The reopen test sets a tight fd limit and verifies reopening one DSO closes the least-recent prior one.

## Dependencies
It depends on `/tmp`, `/proc/self/fd` through `procfs__mountpoint`, process rlimits, DSO and machine structures, and filesystem APIs.

## Integration points
`suite__dso_data` registers `read`, `cache`, and `reopen` subtests. It is included in `builtin-test.c`.

## Risks
Changing `RLIMIT_NOFILE` can affect subsequent test behavior if not restored by broader perf utilities. The helper `test_file` uses a static template buffer. File leak checks depend on procfs availability.

## Test and Build Signals
Runtime signal is `perf test "DSO data tests"` passing all three subtests and reporting no fd leaks.
