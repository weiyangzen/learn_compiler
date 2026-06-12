# Research: sources/llvm-project/libcxx/utils/libcxx/test/android.py

## Purpose
This module provides an Android-device job-limit socket for libc++ tests so host-side parallelism does not overload lower-core Android targets.

## Important APIs and Data Structures
`adb_job_limit_socket()` is the public entry point and returns a Unix-domain socket path. `_get_cpu_count()` probes the Android device CPU count through `adb shell ls /sys/devices/system/cpu`. `_job_limit_socket_thread()` maintains active client sockets and only accepts up to the device CPU count.

## Control Flow
`adb_job_limit_socket()` creates a temporary directory, binds a Unix socket, starts a daemon thread, and returns the socket address. The thread uses `select.select()` over active clients plus the server socket when capacity remains. Accepting a connection sends one byte and holds the client open until it disconnects, using open connections as job tokens.

## Dependencies
It imports `re`, `select`, `socket`, `subprocess`, `tempfile`, `threading`, and `typing.List`. It depends on `adb` being available for accurate device CPU detection, but falls back to one job if probing fails.

## Integration Points
Lit or test executor configuration can use the returned socket as a concurrency limiter for Android runs. It complements `%{exec}` paths that run tests through adb.

## Risks
The temporary directory object is captured only by the daemon thread arguments; socket lifetime depends on process lifetime. The server loop has no explicit shutdown path. CPU probing is best-effort and may return one on adb or device quirks. Unix-domain sockets limit portability to platforms that support them.

## Test/Build Signals
Signals include creating a socket path, connecting up to the detected CPU count, and observing blocked acceptance beyond that until clients close. Android lit runs should show reduced device overload without serializing all tests.
