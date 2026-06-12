# Research: sources/linux/net/ipv6/ila/ila_xlat.c

## Purpose
`ila_xlat.c` implements the IPv6 Identifier-Locator Addressing translation table and the network-namespace hooks that apply ILA locator rewrites on inbound IPv6 traffic. It exposes generic-netlink commands to add, delete, flush, get, and dump mappings, and installs an IPv6 prerouting netfilter hook lazily when the first mapping is added.

## Important APIs/Data Structures
The core mapping object is `struct ila_map`, which stores `struct ila_xlat_params`, an rhashtable node, an RCU `next` pointer for duplicate locator-match chains, and an RCU callback. `struct ila_xlat_params` wraps `struct ila_params` plus an optional ingress `ifindex`.

The rhashtable is keyed by `xp.ip.locator_match` with `rht_params`, while per-bucket spinlocks are selected by `ila_locator_hash()`. `ila_lookup_wildcards()` finds the best runtime mapping for packet translation, and `ila_lookup_by_params()` finds exact netlink-configured mappings.

The public command handlers are `ila_xlat_nl_cmd_add_mapping()`, `ila_xlat_nl_cmd_del_mapping()`, `ila_xlat_nl_cmd_flush()`, `ila_xlat_nl_cmd_get_mapping()`, `ila_xlat_nl_dump_start()`, `ila_xlat_nl_dump()`, and `ila_xlat_nl_dump_done()`. Namespace lifecycle entry points are `ila_xlat_init_net()`, `ila_xlat_pre_exit_net()`, and `ila_xlat_exit_net()`.

## Control Flow
Netlink attributes are parsed by `parse_nl_config()`, which fills locator, locator-match, checksum mode, identifier type, and optional interface index. `ila_add_mapping()` registers the prerouting hook on first use, allocates a map, initializes checksum state, and inserts it into the rhashtable or a per-key RCU sublist ordered by `ila_order()`.

Deletion locks the locator bucket, finds the exact parameter match, then either unlinks a non-head list entry or replaces/removes the rhashtable head. Flush walks the rhashtable and frees each full sublist. Dumps maintain an `ila_dump_iter` with rhashtable walk state and skip count so partially emitted sublists can resume.

Packet handling enters through `ila_nf_input()`, which calls `ila_xlat_addr()`. That function reads the IPv6 destination, looks up a matching ILA map under RCU using packet ingress interface index, and calls `ila_update_ipv6_locator()` when a mapping exists.

## Dependencies
The file depends on Linux rhashtable, RCU, bucket spinlocks, netfilter hooks, generic netlink, and namespace generic storage. ILA-specific types and helpers come from `ila.h`, including `struct ila_net`, `struct ila_params`, `ila_a2i()`, `ila_init_saved_csum()`, and `ila_update_ipv6_locator()`.

## Integration Points
Generic-netlink command registration is external to this file through the ILA family. Runtime translation integrates with IPv6 prerouting through `nf_register_net_hooks()` and `NF_INET_PRE_ROUTING`. Per-net state is resolved via `net_generic(net, ila_net_id)`.

## Risks
Ordering and duplicate handling rely on the rhashtable head plus RCU linked-list convention; errors here can hide more specific interface-scoped mappings or leak old heads. Hook registration is lazy and protected by a global mutex, so namespace teardown must unregister only if registration succeeded. Dump iteration must handle `-EAGAIN` from concurrent rhashtable changes and preserve skip state for sublists.

## Test/Build Signals
Relevant build signals are successful compilation with ILA, generic netlink, netfilter, and IPv6 enabled. Runtime signals include adding a mapping, observing hook registration, dumping mappings across multipart netlink replies, deleting head and non-head mappings, flushing mappings, and sending IPv6 traffic whose destination locator should be rewritten.
