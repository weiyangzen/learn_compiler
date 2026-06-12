# Research: sources/linux/net/netfilter/nfnetlink_log.c

## Purpose
`nfnetlink_log.c` implements the userspace logging backend for netfilter. It lets userspace bind logging instances by group, configure copy mode and batching, receive packet metadata/payloads over nfnetlink, and bind/unbind the logger for protocol families.

## Important APIs/Data Structures
- `struct nfulnl_instance` stores per-group logging state: peer portid/user namespace, queued skb, timer, batching thresholds, copy mode/range, flags, and sequence counters.
- `struct nfnl_log_net` stores a per-net hash table of instances and a global sequence counter.
- `nfulnl_log_packet()` is the `struct nf_logger` callback.
- `nfulnl_recv_config()` handles bind/unbind, protocol family logger binding, mode, timeout, buffer size, queue threshold, and flags.
- `nfulnl_cb[]` registers PACKET as unsupported from userspace and CONFIG as the control path.

## Control Flow
Userspace sends CONFIG commands to create an instance for a group and portid. The netfilter logging API calls `nfulnl_log_packet()`, which looks up the instance, computes message size, optionally adds conntrack and bridge metadata, decides payload copy length from instance and per-rule log info, allocates or reuses a multipart skb, appends one packet message, and flushes when threshold, tailroom, or timer conditions require it. Socket release destroys all instances owned by that portid.

## Dependencies
The module depends on nfnetlink, nf_log, pernet storage, netlink notifier events, timers, RCU/refcounting, optional bridge netfilter metadata, optional conntrack netlink hooks, procfs, and user namespace uid/gid munging.

## Integration Points
It registers `NFNL_SUBSYS_ULOG` and an `nf_logger` named `nfnetlink_log`. `NFULNL_CFG_CMD_PF_BIND` and `PF_UNBIND` bind the logger to protocol families. `/proc/net/netfilter/nfnetlink_log` lists active instances when procfs is enabled.

## Risks
Packet message construction happens in atomic context and can drop logs on allocation or attribute failures. Copy range is bounded by the 16-bit netlink attribute length. Conntrack logging requires `nfnl_ct_hook`; config attempts may autoload conntrack netlink. Instance ownership is tied to the peer portid, and configuration from another socket is rejected.

## Test/Build Signals
Runtime checks include binding/unbinding groups, logging with meta-only and packet-copy modes, queue threshold and timer flushing, sequence flags, conntrack flag autoload behavior, bridge/VLAN metadata, socket close cleanup, and procfs instance output. Build aliases expose nfnetlink ULOG and family logger aliases.
