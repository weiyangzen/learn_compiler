# Research: sources/llvm-project/lldb/include/lldb/Host/Socket.h

## Purpose
Declares LLDB's host socket abstraction, including protocol/mode parsing, connection/listening APIs, shared socket transfer, and IOObject integration.

## Important APIs/Data Structures
`SharedSocket`, abstract `Socket`, enums `SocketProtocol` and `SocketMode`, `HostAndPort`, static `Initialize`/`Terminate`, `CreatePair`, `TcpListen`, `TcpConnect`, `UdpConnect`, option helpers, `Read`, `Write`, `Close`, `Accept`, URI helpers, native socket access, and error helpers.

## Control Flow
Clients initialize socket support, parse schemes/host-port strings, create or connect sockets, listen/accept with optional callbacks and timeouts, then use `IOObject` read/write operations. `SharedSocket` supports socket handoff to a child process.

## Dependencies
Uses `MainLoopBase`, `Timeout`, LLDB private types, `SocketAddress`, `IOObject`, `Status`, `Pipe`, and platform socket headers for Windows or POSIX.

## Integration Points
Used by remote debugging transports, platform connections, JSON or packet protocols, and any network-backed LLDB communication.

## Risks
Cross-platform native socket types and close/error behavior differ. URI parsing and shared socket transfer must handle IPv4/IPv6, TCP/UDP, and child process boundaries correctly.

## Test/Build Signals
Tests should cover scheme parsing, host-port decoding, TCP listen/connect/accept, UDP connect, socket pairs, options, timeout behavior, and close/error mapping.
