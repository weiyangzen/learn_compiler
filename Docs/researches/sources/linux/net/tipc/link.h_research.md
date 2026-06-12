# Research: sources/linux/net/tipc/link.h

## Purpose
`link.h` declares the public interface for TIPC link management and data-plane operations. It defines link-specific error semantics, FSM event constants, receive/timeout event flags, default MTU negotiation value, and all functions used by node, bearer, broadcast, monitor, and netlink code to operate on opaque `struct tipc_link` objects.

## Important APIs/data structures
- `ELINKCONG` aliases link congestion to `EAGAIN`.
- FSM event constants include establish, peer reset, failure, reset, failover begin/end, and synch begin/end events.
- Returned event flags include `TIPC_LINK_UP_EVT`, `TIPC_LINK_DOWN_EVT`, and `TIPC_LINK_SND_STATE`.
- `MAX_PKT_DEFAULT` is the default initial maximum packet size for unicast negotiation.
- Creation APIs: `tipc_link_create()` and `tipc_link_bc_create()`.
- State and property APIs expose up/reset/synching/failover/blocked state, active flag, IDs, names, priority, windows, tolerance, plane, MTU/MSS, receive next, acked value, and peer capabilities.
- Data/protocol APIs include xmit, receive, timeout, reset message/state message construction, validation, tunnel/failover prep, and broadcast peer/ACK/NACK/sync operations.
- Netlink APIs parse properties and add link/broadcast-link records.

## Control flow
Node code creates links, drives FSM events, calls timeout periodically, passes incoming skbs to `tipc_link_rcv()`, and consumes returned link events or state-send requests. Send paths call `tipc_link_xmit()` to populate xmit queues. Management paths update tolerance, priority, abort limit, queue limits, MTU, and stats. Broadcast code creates special broadcast links and calls add/remove peer plus ACK/NACK helpers.

## Dependencies
The header includes `<net/genetlink.h>`, `msg.h`, and `node.h`. It references `struct net`, `struct sk_buff`, `struct sk_buff_head`, `struct tipc_msg`, `struct tipc_gap_ack_blks`, and `struct tipc_nl_msg`.

## Integration points
- Node lifecycle and locking code is the main owner of link objects.
- Bearer transmit consumes xmit queues populated by link code.
- Broadcast code manages namespace-global and per-peer broadcast link state.
- Netlink management uses property parsing and dump helpers.
- Monitor state is embedded in link protocol messages through implementation details behind these APIs.

## Risks
- Function signatures encode queue ownership but not all locking requirements; misuse can corrupt link queues.
- Broadcast helper APIs accept both send and receive link pointers; passing the wrong link kind can corrupt ACK state.
- `tipc_link_validate_msg()` is exposed because higher layers need protocol sanity checks before full processing.

## Test/build signals
- Compile all users after signature changes because the header is broadly consumed.
- API-level tests should assert event flags from receive/timeout paths and behavior around broadcast state-send requests.
