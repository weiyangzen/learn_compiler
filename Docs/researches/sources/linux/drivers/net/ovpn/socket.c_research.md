# Research: sources/linux/drivers/net/ovpn/socket.c

## Purpose
This file wraps userspace-provided TCP or UDP sockets in `struct ovpn_socket`, attaches ovpn callbacks, shares UDP sockets across peers, and releases transport ownership safely.

## Important APIs/Data Structures
- `ovpn_socket_new()` creates or reuses an ovpn socket wrapper for a peer.
- `ovpn_socket_release()` detaches the peer from its socket and frees wrapper resources when the last reference drops.
- Internal `ovpn_socket_attach()` dispatches to TCP or UDP transport-specific attach code.
- The kref release callback calls the matching TCP/UDP detach routine.

## Control Flow
Socket creation locks the underlying `struct sock`, rejects busy TCP sockets, validates UDP encapsulation ownership, reuses existing UDP wrappers for the same ovpn instance, or allocates a new wrapper. New TCP wrappers hold the peer; new UDP wrappers hold the netdev. The code takes a sock reference, attaches transport callbacks, and returns the wrapper. Release clears `peer->sock`, drops the wrapper kref under the socket lock, waits for RCU readers, then performs protocol-specific cleanup and frees resources if this was the last user.

## Dependencies
It depends on kernel socket locking and refcounting, UDP encapsulation state, local peer, TCP, UDP, and I/O headers, and netdevice reference tracking.

## Integration Points
Netlink uses `ovpn_socket_new()` while adding a peer. Peer deletion and teardown use `ovpn_socket_release()`. TCP/UDP files supply the actual attach/detach operations and send functions.

## Risks
The main risks are races between socket reuse, partial detach, and `sk_user_data` readers. UDP sharing makes kref accounting central to avoiding premature detach. TCP release must wait for deferred tx work and drop its held peer reference exactly once.

## Test/Build Signals
Signals include successful TCP attach rejection when already owned, UDP sharing across peers in the same ovpn instance, UDP rejection across different instances, and clean teardown with no lingering `sk_user_data`, sock refs, peer refs, or netdev refs.
