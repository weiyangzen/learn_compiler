# Research: sources/linux/tools/testing/selftests/bpf/io_helpers.c

## Purpose
Implements timed reads for selftests.

## Important APIs/data structures
Exports `read_with_timeout(int fd, char *buf, size_t count, long usec)`.

## Control flow
The function uses `select()` with a microsecond timeout to wait for readability, then performs `read()` when ready and propagates timeout or syscall errors.

## Dependencies
Includes `sys/select.h`, `unistd.h`, and errno.

## Integration points
Used by tests that need bounded blocking behavior when reading pipes, sockets, or process output.

## Risks
`select()` fd limits apply, and timeout precision depends on scheduler behavior. Callers must distinguish timeout return from read errors according to implementation return values.

## Test/build signals
Tests should observe successful reads before timeout and controlled failure when no data arrives.
