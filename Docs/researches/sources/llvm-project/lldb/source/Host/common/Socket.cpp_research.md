# Research: sources/llvm-project/lldb/source/Host/common/Socket.cpp

## Purpose
`Socket.cpp` implements LLDB's common socket abstraction, including socket initialization/termination, protocol selection, TCP/UDP/unix socket factory helpers, socket pairs, host-port parsing, read/write/close, accept-with-timeout, option helpers, and cross-process socket sharing on Windows.

## Important APIs and Data Structures
Key types are `Socket`, `SharedSocket`, `SocketScheme`, `Socket::HostAndPort`, and `Socket::ProtocolModePair`. Important APIs include `Initialize`, `Terminate`, `Create`, `CreatePair`, `TcpConnect`, `TcpListen`, `UdpConnect`, `DecodeHostAndPort`, `Read`, `Write`, `Close`, `GetOption`, `SetOption`, `Accept`, `AcceptSocket`, `GetProtocolAndMode`, and `SharedSocket::CompleteSending`/`GetNativeSocket`.

## Control Flow
Initialization starts Winsock on Windows and is a no-op elsewhere. `Create` selects `TCPSocket`, `UDPSocket`, POSIX `DomainSocket`, or Linux `AbstractSocket` based on protocol and platform support. `Read` and `Write` loop on interrupted `recv`/`send`, set `Status` on failure, and log communication details. `Accept` registers an accept callback with `MainLoop`, optionally schedules a timeout callback, runs the loop, and returns either the accepted socket or timed-out status. `DecodeHostAndPort` parses IPv4/host and bracketed IPv6 strings with a regex.

## Dependencies
The file depends on LLDB socket subclasses, `MainLoop`, `Host`, `SocketAddress`, logging, LLVM regex/string/error support, Winsock APIs on Windows, and POSIX socket headers for Unix domain support.

## Integration Points
Connection code uses protocol/mode decoding to map URL schemes to socket behavior. Remote debugging transports use TCP, UDP, Unix domain, and abstract sockets through this common API. `SharedSocket` supports passing a listening socket into child processes, using a pipe and `WSADuplicateSocket` on Windows.

## Risks
`GetProtocolAndMode` maps `"udp"` to `ProtocolTcp`, which is surprising and should be verified against `ConnectionFileDescriptor` expectations. Host-port parsing requires bracketed IPv6 with a port and may reject some valid address forms. `Read` and `Write` perform single syscalls and can return partial transfers. Cross-platform close/error handling depends on correct `SetLastError` branches.

## Test/Build Signals
Tests should cover protocol factory selection, unsupported protocol errors, socket pairs, TCP listen/connect, UDP creation, host-port parsing including IPv6, partial read/write behavior, EINTR retry, accept timeout, close ownership, and Windows socket sharing when available.
