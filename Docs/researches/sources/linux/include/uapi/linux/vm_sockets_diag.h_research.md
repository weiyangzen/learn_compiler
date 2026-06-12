# Research: sources/linux/include/uapi/linux/vm_sockets_diag.h

## Purpose
Defines netlink diagnostic request and response structures for AF_VSOCK sockets.

## Important APIs/data structures
`struct vsock_diag_req` carries address family, protocol, extension flags, state mask, and inode cookie. `struct vsock_diag_msg` reports type, state, shutdown, source/destination CIDs and ports, inode, and cookie.

## Control flow
A diagnostic client sends a request with desired states and extensions, and the kernel replies with one message per matching vsock socket.

## Dependencies
Includes `linux/types.h`.

## Integration points
Used by socket diagnostic tools, `ss`-style inspection paths, and vsock debugging/monitoring code.

## Risks
State masks and cookies must match sock_diag conventions. Missing extensions or incorrect CID/port reporting can mislead operators debugging VM communication.

## Test/build signals
Signals include netlink diag dumps with active vsock sockets, filtering by state, and matching reported inode/CID/port data to live sockets.
