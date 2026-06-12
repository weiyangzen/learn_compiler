# Research: sources/linux/tools/perf/tests/openat-syscall.c

## Purpose
This file tests basic per-thread counting of the `syscalls:sys_enter_openat` tracepoint. It verifies that the tracepoint count equals a fixed number of generated `openat()` calls.

## Important APIs/data structures
Important structures are `struct evsel`, `struct perf_thread_map`, and perf counts storage. APIs include `thread_map__new_by_tid()`, `evsel__newtp()`, `evsel__open_per_thread()`, `evsel__read_on_cpu()`, `perf_counts()`, and `perf_evsel__close_fd()`.

## Control flow
The test creates a thread map for the current PID, creates the openat tracepoint evsel, opens it per thread, performs 111 `openat(0, "/etc/passwd", O_RDONLY)` calls, reads CPU 0/thread 0 counts, and compares the count with 111.

## Dependencies
It depends on syscall tracepoints, tracefs access, perf event permissions, and `/etc/passwd` being openable. Tracepoint creation or open failures are converted to skips.

## Integration points
This is a compact regression test for perf tracepoint counting and count readback in per-thread mode.

## Risks
The test assumes the monitored thread's tracepoint count is read at index CPU 0/thread 0 after `evsel__open_per_thread()`. It closes file descriptors and deletes the evsel, but does not validate failed `openat()` return values.

## Test/build signals
Registered as `suite__openat_syscall_event` with a permissions skip reason. Failure means counter read failed or the observed count did not match the generated syscall count.
