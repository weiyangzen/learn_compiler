# Research: sources/linux/drivers/net/ovpn/bind.c

## Purpose
This file creates and replaces OpenVPN peer endpoint bindings. A binding records the remote transport address used to identify and send traffic to a peer.

## Important APIs/Data Structures
The public APIs are `ovpn_bind_from_sockaddr` and `ovpn_bind_reset`. The key data structure is `struct ovpn_bind`, declared in `bind.h`, which stores remote and local endpoint addresses plus an RCU head.

## Control Flow
`ovpn_bind_from_sockaddr` validates the sockaddr family, allocates a binding with atomic allocation, copies either IPv4 or IPv6 sockaddr data, and returns the binding or an error pointer. `ovpn_bind_reset` requires the peer lock, atomically replaces `peer->bind` with the new binding through RCU, and schedules the old binding for RCU freeing.

## Dependencies
The file depends on Linux socket address types, netdevice allocation context, RCU replacement helpers, peer locking from `peer.h`, and the binding structure from `bind.h`.

## Integration Points
Netlink peer create/set paths build bindings from userspace-provided addresses. UDP endpoint update logic and receive source matching read `peer->bind` under RCU. Peer teardown replaces or frees bindings through the same lifetime model.

## Risks
Only AF_INET and AF_INET6 are supported; other families return `-EAFNOSUPPORT`. Allocation uses `GFP_ATOMIC`, so memory pressure can fail endpoint updates. Callers must hold `peer->lock` for reset and must treat old bindings as RCU-protected.

## Test/Build Signals
Tests should create IPv4 and IPv6 peer bindings, reject unsupported families, update a peer endpoint while readers run under RCU, and verify old binding memory is freed after the grace period.
