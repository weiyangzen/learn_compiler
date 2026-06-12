# Research: sources/linux/net/tipc/bcast.c

## Purpose
`bcast.c` implements the TIPC broadcast and multicast transmission/receive machinery. It manages the per-net broadcast link, chooses between broadcast and replicast, tracks bearer destination coverage, handles broadcast ACK/sync messages, and filters multicast duplicates during method transitions.

## Important APIs/Data Structures
The internal `struct tipc_bc_base` stores the broadcast link, input queue, destination counts per bearer, primary bearer, broadcast/replicast support flags, forced mode flags, ratio, and computed broadcast threshold. Public functions include `tipc_bcast_init()`, `tipc_bcast_stop()`, `tipc_bcast_xmit()`, `tipc_mcast_xmit()`, `tipc_bcast_rcv()`, `tipc_bcast_ack_rcv()`, `tipc_bcast_sync_rcv()`, peer add/remove helpers, netlink setters, stats reset, `tipc_nlist_*()` helpers, mode/ratio getters, and `tipc_mcast_filter_msg()`.

## Control Flow
Initialization allocates `tipc_bc_base`, initializes the broadcast lock, creates the broadcast link, stores it in `tipc_net`, and enables replicast support with a default ratio. Destination count changes recalculate the primary bearer and broadcast threshold. Transmit paths enqueue through `tipc_link_xmit()`, then flush packets through either one primary bearer or all bearers. Multicast selects broadcast or replicast based on support, forced settings, peer count, and method expiry; when switching method, it sends a sync message. Receive paths validate net ID and link state, feed packets or protocol messages into the broadcast link, then flush retransmit queues and socket input.

## Dependencies
The file depends on TIPC link, node, socket, bearer, message, netlink, and destination-list helpers declared in the TIPC internal headers. It uses sk_buff queues, spinlocks through `tipc_bcast_lock()`, `jiffies`, and sysctl variable `sysctl_tipc_bc_retruni`.

## Integration Points
`core.c` calls `tipc_bcast_init()` and `tipc_bcast_stop()` for each network namespace. Bearer code updates bearer destination counts and sends broadcast packets. Node/link code calls peer add/remove and ACK/sync handlers. Netlink handlers call `tipc_nl_bc_link_set()` for broadcast link properties. Socket multicast uses `tipc_mcast_xmit()` and duplicate filtering.

## Risks
Broadcast state is shared per net namespace and protected by `bclock`; missing the lock can corrupt link state or destination counters. Replicast/broadcast transitions require sync messages to preserve ordering and duplicate filtering. MTU is derived from bearer capabilities and can shrink the broadcast link. Congestion is translated into link count outputs, so callers must interpret `-ELINKCONG` handling correctly. The subset source contains a duplicated-looking call in the sync path worth build verification.

## Test/Build Signals
Signals include successful TIPC build, broadcast link creation per net namespace, multicast delivery to local and remote destinations, method switching under different broadcast ratios, bearer add/remove recalculation, ACK/sync retransmission behavior, netlink setting of window/mode/ratio, and socket wakeups after broadcast receive.
