# Research: sources/icecream/services/pipes.cpp

## Purpose
`pipes.cpp` creates a pipe-like channel with as much buffering as the host allows, reducing context switches and producer/consumer stalls when moving compiler data between processes.

## Important APIs/Data Structures
- `create_large_pipe(int pipefds[2])` is the only exported function.
- It prefers a real pipe with `F_SETPIPE_SZ` when supported, otherwise falls back to `socketpair(AF_UNIX, SOCK_STREAM, ...)`.

## Control Flow
- On Linux-like systems with `F_SETPIPE_SZ`, it first creates a pipe and asks for a 1 MiB buffer.
- If that path is unavailable or not compiled in, it creates a Unix socket pair.
- For socket pairs it tries `SO_SNDBUFFORCE` first, then falls back to `SO_SNDBUF`.

## Dependencies
- POSIX `pipe`, `socketpair`, `fcntl`, and `setsockopt`.
- Declaration from `pipes.h`.

## Integration Points
- Any subprocess launcher or compiler wrapper that streams large artifacts can use this helper instead of raw `pipe()`.

## Risks
- Buffer enlargement errors are mostly ignored by design, so callers cannot tell what capacity they actually received.
- The socket-pair fallback changes semantics slightly compared with a traditional pipe.
- The literal `2 * 1024 * 2024` looks like a probable typo for `2048`, so the requested socket buffer size may be unintended.

## Test/Build Signals
- No direct tests are listed.
- Build is simple and depends only on standard Unix IPC APIs.
