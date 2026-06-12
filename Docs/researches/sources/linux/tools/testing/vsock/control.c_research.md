# Research: sources/linux/tools/testing/vsock/control.c

## Purpose
This file implements a TCP control socket used to coordinate two peer vsock test processes. It prevents races by letting client and server exchange line-oriented markers such as `LISTENING`, `NEXT`, `DONE`, and numeric values.

## Important APIs/Data Structures
The public API includes `control_init()`, `control_cleanup()`, `control_writeln()`, `control_writeulong()`, `control_readulong()`, `control_readln()`, `control_expectln()`, and `control_cmpln()`. The only persistent state is the static `control_fd`.

## Control Flow
`control_init()` resolves the host/port, then either connects as a client or binds/listens/accepts as a server. Writes send a string with `MSG_MORE` followed by newline under the timeout API. Reads grow a heap buffer in chunks until newline, then return a NUL-terminated line. Expect/compare helpers either return a boolean or terminate on mismatch.

## Dependencies
The implementation depends on POSIX sockets, `getaddrinfo()`, `timeout_begin()`/`timeout_check()`/`timeout_end()`, and `setsockopt_int_check()` from `util.c` for `SO_REUSEADDR`. Callers must install signal handling through `init_signals()` so alarms work.

## Integration Points
All multi-peer vsock tests use this control channel before using AF_VSOCK sockets. The generic `run_tests()` barrier protocol in `util.c` builds on these primitives.

## Risks
The API exits the whole process on most errors, so callers cannot recover. It assumes a single global control connection and is not thread-safe. `control_readln()` requires callers to free returned buffers.

## Test/Build Signals
Successful tests print control connection setup messages and proceed through synchronization barriers without timeout. Failures show expected/actual line mismatches, timeout messages, or TCP socket setup errors.
