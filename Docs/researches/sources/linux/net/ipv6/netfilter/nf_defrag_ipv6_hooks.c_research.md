# Research: sources/linux/net/ipv6/netfilter/nf_defrag_ipv6_hooks.c

## Purpose
This file installs the IPv6 netfilter defragmentation hooks used by connection tracking and other consumers. It owns the enable/disable reference count per network namespace and delegates actual reassembly to `nf_conntrack_reasm.c`.

## Important APIs/Data Structures
`ipv6_defrag_ops` contains two `nf_hook_ops`, one for PRE_ROUTING and one for LOCAL_OUT, both at `NF_IP6_PRI_CONNTRACK_DEFRAG`. `defrag6_mutex` serializes per-net user count changes. `defrag_hook` is published through `nf_defrag_v6_hook` and exposes `nf_defrag_ipv6_enable()` and `nf_defrag_ipv6_disable()`.

## Control Flow
Module init initializes the conntrack fragment engine, registers pernet exit handling, and publishes the defrag hook pointer with RCU assignment. `nf_defrag_ipv6_enable()` increments `net->nf.defrag_ipv6_users`; the first user registers the two netfilter hooks. `nf_defrag_ipv6_disable()` decrements the count and unregisters hooks when it reaches zero. At packet time, `ipv6_defrag()` skips packets already tracked or explicitly untracked, calls `nf_ct_frag6_gather()`, returns `NF_STOLEN` for queued fragments, accepts complete or non-fragmented packets, and drops errors.

## Dependencies
It depends on netfilter hook registration, conntrack metadata when enabled, bridge netfilter detection, conntrack zones, and the exported reassembly functions from `nf_conntrack_reasm.c`.

## Integration Points
The file is the registration point for IPv6 defrag users through `nf_defrag_v6_hook`. Conntrack, helpers, and bridge netfilter paths rely on its defrag-user selection so fragment queues are separated by hook direction, bridge context, and conntrack zone.

## Risks
Reference-count overflow is handled with `-EOVERFLOW`, but mismatched enable/disable users could leave hooks registered or unregister too early. Skipping already tracked or untracked packets is necessary to avoid duplicate defrag work. The defrag user key must remain consistent with conntrack zone handling to avoid cross-zone fragment mixing.

## Test/Build Signals
Signals include module init publishing `nf_defrag_v6_hook`, hook registration only on first enable, hook removal on last disable, fragmented traffic returning `NF_STOLEN` until complete, and proper behavior with conntrack zones, bridge PRE_ROUTING, untracked packets, and namespace exit.
