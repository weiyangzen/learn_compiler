# Research: sources/llvm-project/lldb/include/lldb/Host/common/UDPSocket.h

## Purpose
Declares LLDB's UDP socket wrapper for datagram-style host communication.

## Important APIs and Data Structures
`UDPSocket` derives from `Socket` and provides `CreateConnected`, URI reporting, datagram `Send`, `Connect`, and `Listen`; `Accept` is explicitly unsupported and returns an operation-not-supported error.

## Control Flow
A caller creates or connects a UDP socket to a remote endpoint, then sends datagrams through the socket interface. Listen binds an endpoint but does not create stream-like accepted children.

## Dependencies
Depends on the common `Socket` abstraction and LLVM expected/error utilities through overridden methods.

## Integration Points
Provides a transport option for host communication code that can operate over UDP while preserving the same `Socket` base interface used by TCP/domain sockets.

## Risks
UDP has no connection, ordering, or reliability guarantees. Code written for stream sockets must not assume `Accept`, peer liveness, or full-buffer delivery.

## Test/Build Signals
Signals include socket build coverage and any host-network tests that exercise UDP connect/listen/send paths.
