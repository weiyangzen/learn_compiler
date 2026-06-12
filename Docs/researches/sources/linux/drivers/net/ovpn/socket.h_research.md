# Research: sources/linux/drivers/net/ovpn/socket.h

## Purpose
This header defines the ovpn socket wrapper shared by TCP and UDP transport code and declares the public socket lifecycle APIs.

## Important APIs/Data Structures
- `struct ovpn_socket` stores either UDP owner state (`ovpn` plus netdev tracker) or TCP owner state (`peer`), the underlying `struct sock`, a kref, and work items for release/tx processing.
- `ovpn_socket_new()` attaches a kernel socket to a peer.
- `ovpn_socket_release()` detaches and releases a peer's socket reference.

## Control Flow
There is no direct runtime logic in the header. The union layout encodes the protocol-specific ownership model: UDP sockets are shared per ovpn instance, while TCP sockets belong to a single peer.

## Dependencies
It depends on kernel net, kref, and sock headers. It forward-declares `struct ovpn_priv` and `struct ovpn_peer`.

## Integration Points
Netlink creates wrappers from userspace socket fds, peer teardown releases them, UDP uses the instance owner for receive demultiplexing, and TCP uses the peer owner for stream parsing and socket operations.

## Risks
Because the same union storage has different meanings by protocol, code must branch on `sk_protocol` before interpreting fields. Adding a new transport would require extending the lifecycle and release rules.

## Test/Build Signals
Build coverage validates protocol users see the wrapper layout. Runtime signals are correct reference accounting when one UDP socket backs multiple peers and when one TCP socket backs exactly one peer.
