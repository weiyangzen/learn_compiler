# Research: sources/linux/net/netfilter/ipset/ip_set_list_set.c

## Purpose
This file implements the `list:set` ipset type, whose members are references to other ipsets. Packet operations walk member sets in order and apply add, delete, or test to the first appropriate nested set.

## Important APIs/Data Structures
`struct set_elem` is an RCU-protected list node holding a referenced `ip_set_id_t`, backpointer to the owner set, and extension storage. `struct set_adt_elem` carries the target set id, optional reference id, and before/after placement. `struct list_set` owns the member list, configured size, GC timer, net namespace, and parent set pointer. The `set_variant` table wires `kadt`, `uadt`, ADT functions, destroy/flush/head/list/same_set/cancel_gc callbacks.

## Control Flow
Packet-path `list_set_kadt` takes RCU read lock and dispatches to test/add/delete helpers. Tests iterate member sets, suppress sub-counter lookup by default, and match this set's extensions. Add/delete packet operations try each non-expired child set until one succeeds. Userspace `list_set_uadt` resolves member names to set ids, prevents list-to-list loops, resolves optional `NAMEREF`, cleans expired entries, then calls add/delete/test. `list_set_uadd` handles append, before, after, existing updates, timeout replacement, and reference ownership.

## Dependencies
The file depends on ipset core, `ip_set_list.h`, Linux RCU lists, timers, netlink policies, and module infrastructure.

## Integration Points
It registers `list:set` with `IPSET_TYPE_NAME | IPSET_DUMP_LAST`. It integrates with ipset reference counting through `ip_set_get_byname`, `ip_set_put_byindex`, `ip_set_name_byindex`, and child-set `ip_set_add/test/del` calls. `/proc` is not involved; listing is via ipset netlink dump callbacks.

## Risks
Reference management is central: add owns a child set reference, delete/replace/flush must release it after RCU-safe unlink. Loop detection rejects sets with `IPSET_TYPE_NAME` to avoid nested list recursion. Timeout cleanup runs under set lock and must not race with RCU readers. Before/after placement can fail when reference members are absent or expired.

## Test/Build Signals
Build and load `list:set`. Test create with size/timeout, add by name, add before/after another set, duplicate add with and without `exist`, delete with reference constraints, timeout GC, flush/destroy reference release, list dump continuation, and packet-path test/add/delete delegation.
