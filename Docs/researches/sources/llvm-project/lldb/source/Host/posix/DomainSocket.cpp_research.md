# Research: sources/llvm-project/lldb/source/Host/posix/DomainSocket.cpp

## Purpose
Provides LLDB's POSIX Unix-domain socket implementation, including socket pair creation, connect/listen, main-loop based accept registration, URI reporting, and construction from an already-bound native socket.

## Important APIs/Data Structures
Important methods include `DomainSocket::CreatePair`, `Connect`, `Listen`, `Accept`, `GetSocketName`, `GetRemoteConnectionURI`, `GetListeningConnectionURI`, and `FromBoundNativeSocket`. `SetSockAddr` builds `sockaddr_un` with an overridable name offset so subclasses, notably Linux abstract sockets, can reuse the implementation.

## Control Flow
`Connect` validates and builds a `sockaddr_un`, creates an `AF_UNIX/SOCK_STREAM` socket, and calls `connect`. `Listen` removes any existing filesystem socket path, creates the socket, binds it, and listens. `Accept` wraps the listening fd in a shared `DomainSocket` suitable for `MainLoopBase::RegisterReadObject`; the callback accepts a connection and passes a new socket to the caller. `FromBoundNativeSocket` inspects `getsockname` and returns an abstract socket subclass on Linux when `sun_path[0]` is null.

## Dependencies
Uses `lldb/Host/posix/DomainSocket.h`, optional Linux `AbstractSocket`, `MainLoopBase`, `Socket` base helpers, `Status`, `LLDBLog`, LLVM errno/error helpers, and POSIX `socketpair`, `connect`, `bind`, `listen`, `getpeername`, and `getsockname`.

## Integration Points
Feeds `ConnectionFileDescriptor` Unix socket schemes and server-style accept loops. It also integrates with LLDB's generic `Socket` factory and `MainLoopBase` readiness registration.

## Risks
Unix-domain path length is limited by `sockaddr_un::sun_path`; overlong names fail early. `Listen` unconditionally removes the named socket file before binding, which is expected for socket cleanup but dangerous if the name is not controlled. URI construction trims NUL padding and has special behavior for abstract sockets through the name offset.

## Test/Build Signals
Tests should exercise socket pair creation, filesystem socket connect/listen/accept, stale socket path cleanup, invalid long paths, URI round-tripping, and Linux abstract socket detection. Platform build signals come from `sys/un.h`, `SUN_LEN`, BSD `sun_len`, and Linux-only abstract socket includes.
