# Research: sources/linux/net/netfilter/core.c

## Purpose
`core.c` implements the central Netfilter hook registry and slow-path packet dispatch. It manages per-network namespace hook arrays, hook registration/unregistration, RCU-safe hook storage, static branch accounting, queue verdict handling, conntrack hook indirection, and per-net initialization.

## Important APIs/Data Structures
- `struct nf_hook_entries` stores sorted hook entries plus original `struct nf_hook_ops *` pointers.
- `nf_hook_mutex` serializes hook table mutation; RCU protects readers.
- `dummy_ops` and `accept_all()` keep unregistration non-failing by replacing removed hooks before optional compaction.
- Exported APIs include `nf_register_net_hook`, `nf_unregister_net_hook`, `nf_register_net_hooks`, `nf_unregister_net_hooks`, `nf_hook_slow`, `nf_hook_slow_list`, `nf_hook_entries_insert_raw`, and `nf_hook_entries_delete_raw`.
- Conntrack/NAT integration is exposed through RCU hook pointers such as `nf_ct_hook`, `nfnl_ct_hook`, `nf_defrag_v4_hook`, `nf_defrag_v6_hook`, and, with conntrack enabled, `nf_nat_hook`.

## Control Flow
Registration maps a hook operation to one or two protocol families, finds the correct per-net or per-device hook head, grows a sorted entries array, publishes it with `rcu_assign_pointer`, increments static keys, and frees the old array after RCU grace. Unregistration replaces the hook with `accept_all`, decrements accounting, tries to shrink out dummy entries, drops queued packets for that net namespace, and frees old storage. `nf_hook_slow()` iterates hooks from a start index and reacts to `NF_ACCEPT`, `NF_DROP`, `NF_QUEUE`, and `NF_STOLEN` verdicts.

## Dependencies
The file depends on core kernel RCU, mutex, static key, skbuff, net namespace, netdevice, procfs, nf_queue, and optional ingress/egress/family support. Conntrack-specific helpers compile under `CONFIG_NF_CONNTRACK`.

## Integration Points
Network protocol stacks call Netfilter through hook arrays initialized per namespace. nftables, Xtables, BPF Netfilter links, bridge/ARP/IPv4/IPv6 users, ingress/egress paths, nfqueue, logging, conntrack, NAT, and defrag modules integrate by registering hooks or filling exported RCU hook pointers.

## Risks
Hook ordering depends on priority sorting; BPF hooks have an extra uniqueness check for equal priority. Unregistration must never fail, so dummy replacement and later shrink are central to correctness. RCU publication and freeing must match reader expectations. Ingress/egress hooks require a valid device in the same net namespace. `nf_hook_slow()` consumes or frees skbs for non-accept verdicts, so callers must respect the return convention.

## Test/Build Signals
Build coverage should include `CONFIG_NETFILTER`, optional ingress/egress, family bridge/ARP, jump labels, and conntrack. Runtime signals include successful hook registration/unregistration, packet traversal through accept/drop/queue/stolen verdicts, namespace teardown without leaked proc entries, and no RCU or lockdep warnings during concurrent hook updates.
