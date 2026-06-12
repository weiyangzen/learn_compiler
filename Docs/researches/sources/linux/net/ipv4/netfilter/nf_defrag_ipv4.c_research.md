# Research: sources/linux/net/ipv4/netfilter/nf_defrag_ipv4.c

## Purpose
Provides IPv4 netfilter defragmentation hooks used primarily by conntrack and NAT. It registers prerouting and local-output hooks on demand and exposes enable/disable reference counting per network namespace.

## Important APIs/Data Structures
Exports `nf_defrag_ipv4_enable(struct net *net)` and `nf_defrag_ipv4_disable(struct net *net)`. Important data includes `defrag4_mutex`, `ipv4_defrag_ops`, `defrag_hook`, per-net `net->nf.defrag_ipv4_users`, and the RCU global `nf_defrag_v4_hook`.

## Control Flow
Module init registers per-net exit handling and publishes the defrag hook. Enabling takes a mutex, checks refcount overflow, registers IPv4 defrag hooks if this is the first user, and increments the per-net count. The hook skips sockets marked `NODEFRAG`, already tracked conntrack packets in some configs, and untracked packets, then calls `ip_defrag` for fragments and returns `NF_STOLEN` if defrag consumes the skb. Disable decrements the count and unregisters hooks when it reaches zero.

## Dependencies
Depends on IPv4 fragmentation reassembly, netfilter hook registration, conntrack zones when enabled, bridge netfilter fragment-user selection, RCU-published defrag hook pointer, and per-net namespace state.

## Integration Points
Conntrack/NAT modules request defrag by calling the exported enable API or via the generic `nf_defrag_v4_hook`. Hooks run before conntrack at `NF_IP_PRI_CONNTRACK_DEFRAG`.

## Risks
Reference counting must remain balanced across modules and namespaces. Defrag user selection incorporates conntrack zones and bridge ingress, so wrong user IDs can mix fragment queues. `NF_STOLEN` return semantics mean callers must not continue processing skb fragments consumed by reassembly.

## Test/Build Signals
Runtime tests should enable multiple users, verify hook registration only on first enable and removal on final disable, test fragment reassembly in prerouting/local-output, bridge ingress fragments, zone-separated conntrack fragments, and namespace exit cleanup.
