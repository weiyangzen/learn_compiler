# Research: sources/llvm-project/lldb/tools/debugserver/source/libdebugserver.cpp

## Purpose

`libdebugserver.cpp` provides an embedded-library entry point, `debug_server_main(int fd)`, that runs a reduced debugserver remote-protocol loop over an already-open file descriptor.

## Important APIs and Data Structures

- Reduced `RNBRunLoopMode` supports remote-protocol startup, inferior executing, and exit.
- Shared globals include `g_remoteSP`, `g_disable_aslr`, `g_isatty`, `g_pid`, and `g_sigpipe_received`.
- Helpers mirror standalone debugserver for remote startup, signal logging, process-state changes, and inferior execution.

## Control Flow

`debug_server_main` disables tty logging, installs SIGPIPE handling, creates `RNBRemote`, adopts the supplied fd with `RNBSocket::useFD`, starts the remote data thread, waits for remote packets, then enters the inferior event loop. The event loop flushes stdio, dispatches packets synchronously or asynchronously according to process run state, sends stop notifications on stop-count changes, kills a running inferior if the read thread exits, stops the remote data thread, and invalidates the context process ID.

## Dependencies

Depends on DNB process/event APIs, `RNBRemote`, `RNBContext`, `RNBSocket`, `SysSignal`, logging utilities, and POSIX signal/select/socket headers.

## Integration Points

Exposed through `libdebugserver.h` for embedders that already own the communication channel. It reuses the same RNB/DNB stack as the executable but omits command-line parsing, transport listen/connect, launch-mode setup, platform mode, and applist logic.

## Risks

The library loop assumes the fd is valid and protocol setup arrives from the peer. Compared with standalone debugserver, error cleanup is less configurable and may kill a running inferior on read-thread exit. Mirrored logic can drift from `debugserver.cpp` behavior over time.

## Test and Build Signals

Build signals are successful compilation into the debugserver library variant. Runtime signals include embedding over an fd, correct packet startup, attach handling via remote packets, stop notification behavior, and cleanup after peer disconnect.
