# Research: sources/linux/net/netfilter/nfnetlink.c

## Purpose
`nfnetlink.c` provides the NETLINK_NETFILTER kernel socket and the common dispatcher for netfilter nfnetlink subsystems. It registers subsystem callback tables, routes single messages and batches, owns per-subsystem mutexes, handles multicast groups, and creates one netlink socket per network namespace.

## Important APIs/Data Structures
- `nfnetlink_subsys_register()` and `nfnetlink_subsys_unregister()` publish `struct nfnetlink_subsystem` entries in the global table.
- `nfnl_lock()` and `nfnl_unlock()` expose per-subsystem serialization.
- `nfnetlink_send()`, `nfnetlink_unicast()`, `nfnetlink_broadcast()`, and `nfnetlink_has_listeners()` are exported send helpers used by subsystem modules.
- `struct nfnl_info` carries decoded message context to callbacks.
- `struct nfnl_err` queues per-message acknowledgements during batch processing.

## Control Flow
`nfnetlink_rcv()` validates message shape and `CAP_NET_ADMIN`, then either dispatches a batch beginning with `NFNL_MSG_BATCH_BEGIN` or uses `netlink_rcv_skb()` for one message. Single-message dispatch finds the subsystem and callback under RCU, parses attributes using the callback policy, and runs either under RCU or the subsystem mutex based on callback type. Batch processing locks the subsystem, validates generation id support, clones the skb, walks all messages for the same subsystem, collects ack/error responses, then commits or aborts through the subsystem transaction hooks.

## Dependencies
The file depends on generic netlink socket support, per-network namespace registration, module autoloading, netfilter nfnetlink headers, lockdep, and optional conntrack event listener tracking.

## Integration Points
Every nfnetlink subsystem in this group registers a `struct nfnetlink_subsystem` here. Trace, log, queue, account, helper, timeout, hook, and OSF modules all use the exported send/registration APIs. The bind/unbind callbacks map multicast group subscriptions to subsystem autoloading and conntrack listener state.

## Risks
`NFNL_MAX_ATTR_COUNT` exists to prevent callback-provided attr counts from overflowing stack arrays. Batch replay is complex: `-EAGAIN` can restart after module autoload or commit validation. Incorrect callback type selection can violate RCU or mutex assumptions. Userspace batches must contain messages for a single subsystem.

## Test/Build Signals
Build signals include pernet socket creation and exported symbols. Runtime tests should cover subsystem autoload, single commands, nftables-style batches with valid and stale generation ids, ack aggregation, permission denial without `CAP_NET_ADMIN`, and multicast listener behavior.
