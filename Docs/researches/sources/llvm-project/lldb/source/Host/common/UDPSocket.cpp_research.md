# Research: sources/llvm-project/lldb/source/Host/common/UDPSocket.cpp

## Purpose
Implements LLDB's UDP send socket wrapper. Unlike TCP, it does not support generic `Connect` or `Listen`; callers use `CreateConnected` to configure a remote datagram target.

## Important APIs/Data Structures
- `UDPSocket` derives from `Socket` with `ProtocolUdp`.
- `m_sockaddr` stores the resolved remote address.
- `Send` calls `sendto` with the stored remote endpoint.
- `CreateConnected` resolves a host/port, creates a datagram socket, stores the remote address, and binds a local source address with dynamic port.

## Control Flow
`CreateConnected` decodes host and port, calls `getaddrinfo` for IPv4 datagram addresses, creates the first viable socket, and frees resolver results. It binds to loopback for localhost targets, otherwise wildcard, then sets port zero so the kernel chooses the source port. `GetRemoteConnectionURI` formats `udp://[ip]:port` from `m_sockaddr`.

## Dependencies
Depends on `UDPSocket.h`, `Socket`, `SocketAddress`, LLDB logging, POSIX socket headers, and `getaddrinfo`.

## Integration Points
Used by LLDB components that send UDP packets to a known host/port, with URI reporting compatible with the host socket abstraction.

## Risks
`Connect` and `Listen` always return “Not supported”, so generic socket callers must know UDP setup uses `CreateConnected`. The return values from `bind` and `getsockname` are assigned but not checked, making local binding failures easy to miss. Only `AF_INET` is requested.

## Test/Build Signals
Tests should cover valid host/port decoding, localhost versus wildcard bind choice, sendto behavior against a UDP receiver, unsupported `Connect`/`Listen`, and error reporting when resolution or socket creation fails.
