# Research: sources/linux/tools/testing/selftests/bpf/urandom_read.c

## Purpose
`urandom_read.c` is a user-space target program for USDT and symbol-versioning selftests. It reads `/dev/urandom`, fires semaphore and semaphore-less USDT probes from the executable and shared libraries, and calls versioned library APIs.

## Important APIs/data structures
`urandom_read()` performs repeated reads and triggers `urand:read_without_sema`, `urand:read_with_sema`, `urandlib:read_without_sema`, and `urandlib:read_with_sema`. `urand_read_with_sema_semaphore` is placed in `.probes` for SystemTap semaphore support. External functions are supplied by `urandom_read_aux.c`, `urandom_read_lib1.c`, and `urandom_read_lib2.c`. `COMPAT_VERSION()` declares an old alias for `urandlib_api`.

## Control flow
`main()` opens `/dev/urandom`, parses optional iteration count, and optionally enters a PID-reporting handshake: it repeatedly writes its PID to stdout until the parent closes the pipe and `SIGPIPE` sets `parent_ready`. It then runs `urandom_read()`, calls current/old/same-offset versioned APIs, closes the fd, and exits.

## Dependencies
It depends on SystemTap `sdt.h`, libbpf internal versioning macros, POSIX file/signal APIs, and linked companion objects/libraries. Runtime depends on `/dev/urandom`.

## Integration points
BPF USDT tests execute this binary as a trace target, optionally using the PID handshake to attach before probes fire. Shared library functions test USDTs and symbol versions outside the main executable.

## Risks
The parent-ready handshake intentionally depends on `SIGPIPE` from stdout closure; different harness plumbing can hang if stdout is not closed. `read()` return values are ignored. Versioning macros depend on linker support and correct shared-library build flags. The semaphore symbol name must match SystemTap conventions.

## Test/build signals
Success is silent exit 0 after firing probes and calling versioned APIs. Build/link success validates companion objects, `sdt.h`, and symbol-version macros. Tracing tests validate observed USDT counts and symbol version resolution.
