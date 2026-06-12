# Research: sources/linux/net/can/j1939/j1939-priv.h

## Purpose
`j1939-priv.h` is the internal contract for the J1939 implementation. It defines private objects, skb control-block layout, socket/session state, helper predicates, and cross-file function prototypes.

## Important APIs/data structures
- `struct j1939_priv` owns per-netdevice J1939 state: ECU list/cache, locks, active transport sessions, socket list, RX refs, and transport packet limit.
- `struct j1939_ecu` represents a named ECU, its claimed address, claim timer, kref, and local user count.
- `struct j1939_addr` and `struct j1939_sk_buff_cb` carry decoded J1939 metadata in `skb->cb`.
- `struct j1939_session` describes transport/simple transfer state, timers, packet counters, owning socket, skb queue, and lifecycle state.
- `struct j1939_sock` extends `struct sock` with bind/connect state, filters, pending skb count, wait queue, and queued sessions.
- Inline helpers validate addresses and identify PDU1 PGNs.

## Control flow
The header itself has no runtime flow, but it defines the handoff path used by implementation files: `main.c` decodes CAN frames into `j1939_sk_buff_cb`, `address-claim.c` resolves names, transport functions manage sessions, and `socket.c` filters and queues data to user sockets.

## Dependencies
It depends on the public `linux/can/j1939.h` uapi and `net/sock.h`. It also assumes kernel skb control blocks are large enough for `struct j1939_sk_buff_cb`, enforced by `BUILD_BUG_ON()` in `j1939_skb_to_cb()`.

## Integration points
Every listed J1939 C file includes this header. It also references transport functions from `transport.c`, which is built by the local Makefile but is outside this work item.

## Risks
Because `j1939_sk_buff_cb` overlays `skb->cb`, adding fields can break the size assertion. Session and socket state are shared across timers, receive callbacks, and release paths, so lock ownership and refcounting must stay aligned with these definitions. Public uapi types such as `name_t`, `pgn_t`, and `priority_t` shape every address/filter decision.

## Test/build signals
Build signals include successful cross-object linking of all declared J1939 symbols and `BUILD_BUG_ON()` checks for control-block and socket layout. Runtime signals include decoded skb metadata reaching sockets and transport sessions without corruption.
