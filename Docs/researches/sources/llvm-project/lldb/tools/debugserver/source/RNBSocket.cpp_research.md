# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBSocket.cpp

## Purpose

`RNBSocket.cpp` implements debugserver transport setup and byte I/O for TCP listening, reverse connection, inherited file descriptors, optional lockdown sockets, and file-backed communication.

## Important APIs and Data Structures

- `RNBSocket::Listen`, `Connect`, `useFD`, `OpenFile`, `Disconnect`, `Read`, `Write`, and `ClosePort` manage the transport lifecycle.
- `PortBoundCallback` notifies callers when port 0 has been resolved to an actual port.
- `SetSocketOption` wraps `setsockopt` for options such as `SO_REUSEADDR` and `TCP_NODELAY`.

## Control Flow

`Listen` resolves addresses, creates/binds/listens on sockets, optionally promotes `*` to any-address binding, reports the bound port, waits through `kqueue` for an acceptable incoming connection, rejects unexpected peers for non-any bindings, closes listener sockets, and disables Nagle on the accepted socket. `Connect` iterates resolved addresses until a TCP connect succeeds. `Read` retries transient read errors, marks EOF/error as disconnected, trims trailing whitespace, and logs packet text. `Write` performs a single write and requires the full length to be accepted.

## Dependencies

Depends on BSD sockets, `kqueue`, `fcntl`, `termios`, `lldb_private::SocketAddress`, `DNBError`, `DNBLog`, `DNBTimer`, and optional lockdown APIs.

## Integration Points

Used as `RNBRemote::Comm()` by `debugserver.cpp` and `libdebugserver.cpp`. It is the transport layer below the remote packet reader thread and above OS socket/file descriptors.

## Risks

`Write` does not loop for partial writes, so large or interrupted writes fail instead of completing. `Read` trims trailing whitespace, which assumes packet framing tolerates that behavior. `ClosePort` only closes descriptors greater than zero, leaving fd 0 untouched by design but surprising for inherited transports. Address filtering must stay aligned with `SocketAddress` equality semantics.

## Test and Build Signals

Build signals include availability of `kqueue` and socket APIs on supported debugserver platforms. Runtime signals include successful localhost/any-host listen, port-zero callback behavior, reverse connect success, inherited fd handling, lockdown connect when enabled, and no packet loss under remote protocol traffic.
