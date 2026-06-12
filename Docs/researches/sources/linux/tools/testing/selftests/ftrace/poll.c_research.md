# Research: sources/linux/tools/testing/selftests/ftrace/poll.c

## Purpose
Provides a simple helper for polling a file for `POLLIN` or `POLLPRI`, used by ftrace shell tests.

## Important APIs/Data Structures
Uses `struct pollfd`, command options `-I`, `-P`, `-t`, a 4096-byte drain buffer, `open`, `read`, and `poll`.

## Control Flow
Parses options, opens the target file, drains readable data for `POLLIN`, polls once with the requested timeout, and returns `1` on timeout or `0` on event/interruption.

## Dependencies
Requires standard POSIX file and poll APIs.

## Integration Points
Built as `TEST_GEN_FILES := poll` for shell tests that need deterministic polling behavior on tracing files.

## Risks
Treats `EINTR` as non-error success. Error messages concatenate `failed to open` and `perror` text without a separator.

## Test/Build Signals
Exit `0` means event or interrupt, exit `1` means timeout, and `-1` style returns indicate usage/open/poll errors.
