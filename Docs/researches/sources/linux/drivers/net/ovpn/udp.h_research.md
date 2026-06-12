# Research: sources/linux/drivers/net/ovpn/udp.h

## Purpose
This header declares the UDP transport operations used by the ovpn socket wrapper and transmit path.

## Important APIs/Data Structures
- `ovpn_udp_socket_attach()` configures a UDP socket as an ovpn UDP tunnel socket.
- `ovpn_udp_socket_detach()` removes ovpn UDP tunnel callbacks and ownership.
- `ovpn_udp_send_skb()` sends a prepared skb to a peer over UDP.

## Control Flow
There is no runtime logic in the header. The prototypes define the expected integration points for UDP attach, detach, and per-packet output.

## Dependencies
It depends on `struct ovpn_socket`, `struct ovpn_peer`, `struct ovpn_priv`, `struct socket`, `struct sock`, and `struct sk_buff` declarations from included or prior headers.

## Integration Points
`socket.c` dispatches to these functions when the underlying socket protocol is UDP. Encrypted packet output calls `ovpn_udp_send_skb()`, and socket release calls the detach path.

## Risks
As with `netlink.h`, some types are only forward-declared or expected from includers. Incorrect include ordering could expose missing type definitions. Attach/detach functions must remain consistent with the UDP ownership model in `socket.c`.

## Test/Build Signals
Build coverage validates prototype visibility. Runtime signals are successful UDP socket encapsulation, DATA_V2 receive callback invocation, transmit through UDP tunnel helpers, and clean detach clearing encapsulation callbacks.
