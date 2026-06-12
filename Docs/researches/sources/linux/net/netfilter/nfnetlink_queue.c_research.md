# Research: sources/linux/net/netfilter/nfnetlink_queue.c

## Purpose
`nfnetlink_queue.c` implements the NFQUEUE packet queue handler. It queues packets to a userspace netlink peer, serializes packet metadata and payload, receives verdicts or batch verdicts, optionally mangles packets, reinjects them into hook traversal, and cleans queues on device, netlink socket, or namespace teardown.

## Important APIs/Data Structures
- `struct nfqnl_instance` stores one queue: packet rhashtable, FIFO list, peer portid, copy settings, queue limits, counters, flags, lock, and id sequence.
- `nfqh` is the registered `struct nf_queue_handler` with `outfn = nfqnl_enqueue_packet`.
- `nfqnl_build_packet_message()` serializes one queued packet into nfnetlink attributes.
- `nfqnl_recv_verdict()` and `nfqnl_recv_verdict_batch()` consume userspace verdicts and dequeue entries.
- `nfnl_queue_net` owns per-net queue instance buckets.

## Control Flow
CONFIG binds or unbinds a queue instance, sets copy mode/range, maximum queue length, and flags. When a netfilter rule queues a packet, `nfqnl_enqueue_packet()` looks up the queue, rejects copy-none mode, handles protocol fields and unconfirmed conntrack safety, segments GSO packets when needed, builds a netlink packet message, inserts the entry into both hash and FIFO before unicast, and applies fail-open if configured. Verdict handling validates queue ownership and verdict range, dequeues the entry, applies conntrack attributes, bridge VLAN/L2 updates, payload mangling, mark and priority changes, then reinjects.

## Dependencies
The file depends on nfnetlink, `nf_queue`, skb/GSO helpers, route recalculation for IPv4/IPv6 local output, optional bridge netfilter, optional conntrack netlink hooks, optional secmark and cgroup classid, rhashtable, netdevice and netlink notifiers, procfs, and an ordered cleanup workqueue.

## Integration Points
`nf_register_queue_handler()` connects this module to netfilter's `NF_QUEUE` verdict path. `NFNL_SUBSYS_QUEUE` exposes PACKET, VERDICT, CONFIG, and VERDICT_BATCH messages. `/proc/net/netfilter/nfnetlink_queue` reports queue state when procfs is enabled. Netdevice down events drop associated queued packets.

## Risks
Queued packets hold hook traversal state and must be reinjected under RCU assumptions. Unconfirmed conntrack entries are dropped in cases where cloned segments could race conntrack extension updates. Packet message allocation or unicast failure can drop or fail-open packets depending on flags. Payload mangling must preserve minimum transport offset and valid lengths. Queue ownership is enforced by portid.

## Test/Build Signals
Runtime tests should cover bind/unbind, copy meta/packet modes, queue length overflow, fail-open, GSO segmentation, single and batch verdicts, payload mangling, mark/priority updates, bridge VLAN/L2 attributes, conntrack attributes, device-down flushing, socket-close cleanup, and procfs output. Module init also verifies workqueue, pernet ops, notifiers, nfnetlink subsystem, and queue handler registration.
