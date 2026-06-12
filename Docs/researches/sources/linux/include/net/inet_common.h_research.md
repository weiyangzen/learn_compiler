# Research: sources/linux/include/net/inet_common.h

## Purpose
Declares common IPv4 INET socket operations and helpers that are also reused by IPv6 protocol implementations.

## Important APIs/Data Structures
Exports `inet_stream_ops` and `inet_dgram_ops`, plus release, connect, accept, send/recv, shutdown, listen, bind, getname, ioctl, control socket creation, error receive, GRO, and GSO entry points. Bind flags control deferred port allocation, locking, BPF caller context, and privileged-port checks.

## Control Flow
Socket syscall paths dispatch into these common functions through protocol ops. Control sockets are created and later destroyed with `inet_ctl_sock_destroy()`. GRO callers use the indirect-call helper to enforce recursion limits before invoking protocol GRO callbacks.

## Dependencies
Depends on indirect call wrappers, net core types, netdev features, and socket base definitions.

## Integration Points
Shared by IPv4 and IPv6 stream/datagram sockets, TCP/UDP protocol ops, control sockets, GRO/GSO paths, and BPF-assisted bind handling.

## Risks
`__inet_bind()` behavior depends on flag combinations; skipping locks or capability checks must be intentional. GRO recursion guard uses `NAPI_GRO_CB`, so callers must be in a valid GRO context.

## Test/Build Signals
Signals include IPv4/IPv6 socket operation tests, bind flag behavior, control socket lifecycle, datagram error receive, GRO/GSO compilation, and listen/accept paths.
