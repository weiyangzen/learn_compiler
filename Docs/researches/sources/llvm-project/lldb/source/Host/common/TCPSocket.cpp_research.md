# Research: sources/llvm-project/lldb/source/Host/common/TCPSocket.cpp

## Purpose
Provides LLDB's cross-platform TCP socket implementation, including client connections, listening sockets, accepted sockets, endpoint URI reporting, and TCP options.

## Important APIs/Data Structures
- `TCPSocket` derives from `Socket` with protocol `ProtocolTcp`.
- `m_listen_sockets` maps listening fds to bound `SocketAddress` values.
- `CreatePair()` builds a localhost listener/client/accepted-socket pair.
- `Connect`, `Listen`, `Accept`, `CloseListenSockets`, and endpoint getters are the primary API surface.

## Control Flow
`Connect` decodes `host:port`, resolves addresses, creates a socket for each candidate, sets the port, attempts `connect`, enables `TCP_NODELAY`, and returns on first success. `Listen` resolves bind candidates, enables `SO_REUSEADDR`, binds localhost specifically or wildcard for non-localhost, listens, records dynamic port zero, and stores successful fds. `Accept(MainLoopBase&)` registers each listener with the main loop, accepts readiness callbacks, filters unexpected remote addresses for non-wildcard listeners, applies `TCP_NODELAY`, and invokes the supplied socket callback.

## Dependencies
Uses LLDB `Socket`, `SocketAddress`, `MainLoopBase`, `Status`, and host logging. System dependencies include `arpa/inet.h`, `netinet/tcp.h`, `sys/socket.h`, Winsock on Windows, and LLVM errno/error utilities.

## Integration Points
Used by LLDB remote communication, debugserver/gdb-remote transport, and tests requiring local TCP pairs. `GetListeningConnectionURI` and `GetRemoteConnectionURI` feed connection URL plumbing.

## Risks
Connection failure reporting collapses all candidate failures into a generic message. The accept filter compares only IP address through `SocketAddress::operator==`, not port. Listener setup can leave multiple open fds for dual-stack/address-list results, so destructor cleanup is important.

## Test/Build Signals
Exercise localhost port-zero listen/connect, wildcard listen, IPv4/IPv6 address resolution, `CreatePair`, callback accept, and Windows/POSIX builds. Runtime signals include successful `connection://[...]` URI generation and no leaked listener fds after destruction.
