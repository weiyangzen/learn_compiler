# Research: sources/icecream/services/logging.cpp

## Purpose
`logging.cpp` configures Icecream’s runtime logging sinks, verbosity routing, log rotation via `SIGHUP`, and a file-descriptor-backed stream mode used when wrapping tools like ccache.

## Important APIs/Data Structures
- `setup_debug()` chooses the sink, stores verbosity, sets Linux segfault output, and installs the `SIGHUP` handler.
- `reset_debug_if_needed()` lazily reloads the sink after a signal and emits optional test markers.
- `close_debug()` and `flush_debug()` manage stream lifetime around shutdown or fork.
- Internal `ofdbuf` and `ccache_stream()` adapt an existing writable FD into an `ostream`.

## Control Flow
- Setup selects one of three outputs: explicit log file, `UNCACHED_ERR_FD`, or `stderr`.
- Verbosity gates assign each global stream pointer either the real output or `/dev/null`.
- `SIGHUP` only flips `reset_debug_needed`; the actual reopen happens later in `reset_debug_if_needed()`.
- Test-only environment variables can inject marker lines after a reset.

## Dependencies
- `logging.h` inline APIs and globals.
- POSIX file, signal, and environment APIs.
- Linux-only `dlopen("libSegFault.so")` and `SEGFAULT_OUTPUT_NAME`.

## Integration Points
- Every service helper logs through the globals configured here.
- `util.cpp` explicitly calls `flush_debug()` before `fork()`.
- Test infrastructure can steer log behavior through `ICECC_TEST_FLUSH_LOG_MARK`, `ICECC_TEST_LOG_HEADER`, and `UNCACHED_ERR_FD`.

## Risks
- Logging state is global and process-wide; concurrent reconfiguration would be fragile.
- `signal()`-based handling is simple but less controlled than `sigaction()`.
- Reusing a static `ofdbuf` for `UNCACHED_ERR_FD` means the FD choice is effectively sticky.

## Test/Build Signals
- No standalone test file targets logging directly, but several test-only environment hooks are embedded here.
- Build on Linux pulls in `libdl`; non-Linux paths compile without that branch.
