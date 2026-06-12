# Research: sources/linux/tools/testing/vsock/timeout.c

## Purpose
This file implements a small alarm-based timeout API for blocking single-threaded vsock test operations. It prevents tests from hanging indefinitely in `connect`, `accept`, `send`, `recv`, and related calls.

## Important APIs/Data Structures
Public functions are `sigalrm()`, `timeout_begin()`, `timeout_check()`, `timeout_end()`, and `timeout_usleep()`. State is a static volatile boolean `timeout` set by the SIGALRM handler.

## Control Flow
Callers start a timeout with `alarm(seconds)`, run a blocking operation in a retry loop, call `timeout_check()` after interruptions or attempts, and finally call `timeout_end()` to cancel the alarm and reset state. `timeout_usleep()` wraps `nanosleep()` for use inside timeout sections.

## Dependencies
This API depends on process SIGALRM handling and must be paired with `init_signals()` from `util.c`. It uses `alarm(2)` and therefore conflicts with other alarm/setitimer users in the same process.

## Integration Points
The control channel and socket helper routines use this API around blocking syscalls. Test files rely on it indirectly through `send_buf()`, `recv_buf()`, `vsock_connect_fd()`, and accept helpers.

## Risks
Timeouts cannot be nested safely. The API is process-global and unsuitable for threaded sections using SIGALRM for other purposes. If a caller forgets `timeout_end()`, subsequent operations can inherit stale timeout behavior.

## Test/Build Signals
Runtime failures appear as `<operation> timed out`. Successful test runs complete barriers and socket operations without lingering alarm state.
