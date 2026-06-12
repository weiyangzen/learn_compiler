# Research: sources/linux/net/bridge/br_multicast_eht.c

## Purpose

`br_multicast_eht.c` implements Explicit Host Tracking for bridge multicast snooping. EHT refines source-filtering behavior by tracking which host behind a bridge port reported each source. This allows fast leave and source deletion to remove a source only when the last interested host disappears, rather than treating the whole port group as one anonymous listener.

The file is a companion to `br_multicast.c`; it does not parse packets directly. Instead, the main IGMPv3/MLDv2 state machine passes parsed group records, host addresses, and source arrays to `br_multicast_eht_handle`.

## Important APIs/Data Structures

- `struct net_bridge_group_eht_host`: per-host state under a `net_bridge_port_group`. It is stored in `pg->eht_host_tree`, carries host address, filter mode, a count of tracked source entries, and a list of set entries.
- `struct net_bridge_group_eht_set`: per-source set under a port group. It is stored in `pg->eht_set_tree`, has a source address, an rbtree of host entries for that source, a timer, and GC metadata.
- `struct net_bridge_group_eht_set_entry`: relation between one host and one source set. It is stored in the set's `entry_tree`, linked into the host's `set_entries`, has its own timer, and is freed through multicast GC.
- `union net_bridge_eht_addr`: generic IPv4/IPv6 address storage used for host and source keys.
- Public entry points are `br_multicast_eht_clean_sets`, `br_multicast_eht_handle`, and `br_multicast_eht_set_hosts_limit`.
- Core lookup/create/delete helpers are `br_multicast_eht_host_lookup`, `br_multicast_eht_set_lookup`, `br_multicast_eht_set_entry_lookup`, `__eht_lookup_create_host`, `__eht_lookup_create_set`, `__eht_lookup_create_set_entry`, `br_multicast_create_eht_set_entry`, and `br_multicast_del_eht_set_entry`.

## Control Flow

The top-level `br_multicast_eht_handle` first checks whether EHT is enabled for the port group. In this implementation it is tied to `BR_MULTICAST_FAST_LEAVE` on the bridge port. It copies the reporting host address into a `union net_bridge_eht_addr`, then dispatches to IPv4 or IPv6 handlers based on the address size.

Protocol-specific handlers map IGMPv3 and MLDv2 record types to generic EHT operations. ALLOW records add entries for INCLUDE hosts or remove entries for EXCLUDE hosts. BLOCK records do the inverse. MODE_IS_INCLUDE and CHANGE_TO_INCLUDE run include conversion; MODE_IS_EXCLUDE and CHANGE_TO_EXCLUDE run exclude conversion.

Creation flows through `br_multicast_create_eht_set_entry`. It rejects zero source entries except for the special auto-created EXCLUDE zero-source marker, creates or reuses a source set, creates or reuses a host object while respecting the host limit, creates or reuses a host-in-set entry while respecting per-host source limits, and arms both entry and set timers using the multicast group membership interval.

Deletion flows through `br_multicast_del_eht_set_entry`, `__eht_del_set_entry`, and `br_multicast_del_eht_set`. Removing a set entry unlinks it from the source tree and host list, decrements host source count for non-zero entries, queues the object on `br->mcast_gc_list`, and destroys the host when it has no remaining set entries. Removing a set deletes all contained entries, unlinks the set, and queues it for GC.

Mode conversion is handled by `__eht_inc_exc` and `br_eht_convert_host_filter_mode`. When a host changes filter mode or a state-change report arrives, the host's old entries can be flushed, new report entries are installed, missing source sets cause matching `net_bridge_group_src` entries to be removed from the main multicast state, and TO_INCLUDE can shorten set timers to last-member-query time to avoid keeping stale sources.

Timer callbacks `br_multicast_eht_set_entry_expired` and `br_multicast_eht_set_expired` take `br->multicast_lock`, verify that the object is still linked and not rearmed, then delete the specific entry or whole set. `br_multicast_eht_clean_sets` is used by port group teardown to remove all EHT state below that group.

## Dependencies

This file depends on bridge multicast internals from `br_private.h` and `br_private_mcast_eht.h`. It uses bridge multicast helpers from `br_multicast.c`, including `br_multicast_find_group_src`, `br_multicast_del_group_src`, `br_multicast_gmi`, `br_multicast_lmqt`, `br_multicast_eht_hosts_inc`, `br_multicast_eht_hosts_dec`, and host-limit predicates.

Kernel dependencies include rbtree storage, hlist linkage, timers, workqueues, `GFP_ATOMIC` allocation, `jiffies`, and IPv6 support under `CONFIG_IPV6`.

## Integration Points

- `br_multicast.c` calls `br_multicast_eht_handle` from IGMPv3 and MLDv2 source-record transition handlers.
- `br_multicast_del_pg` calls `br_multicast_eht_clean_sets` before deleting source entries and the port group.
- `br_multicast_eht_should_del_pg` and host limit helpers are declared outside this file and influence whether the main multicast state deletes an empty port group after EHT changes.
- The port-level limit set by `br_multicast_eht_set_hosts_limit` controls host allocation under each port group and is initialized when ports are added.

## Risks

EHT state mirrors and constrains the main `src_list` state. Any mismatch between EHT set deletion and `net_bridge_group_src` deletion can leave a source forwarded after the last host left, or remove a source while some host still needs it.

Address handling is byte-oriented and depends on correct `addr_size` selection. IPv4 and IPv6 addresses are copied into the same union and compared with `memcmp`; stale bytes must be zeroed consistently before comparisons.

The zero-source marker is intentionally special for EXCLUDE hosts. Counting it as a normal source or deleting it at the wrong time would break per-host source limits and filter-mode reconstruction.

Timers and GC are tightly coupled to `br->multicast_lock`. Deleting entries from timer callbacks, report handlers, and port-group teardown must avoid double deletion, dangling rb nodes, and freeing while readers still see the object.

## Test/Build Signals

Builds should cover both IPv6 and non-IPv6 configurations because IPv6 EHT handlers are conditional. Warning-free builds should confirm the EHT declarations in `br_private_mcast_eht.h` match the functions used here.

Runtime tests should enable bridge multicast fast leave, send IGMPv3 and MLDv2 reports from multiple host addresses behind one port, and verify that source entries persist until the final host leaves. Important cases are INCLUDE to EXCLUDE conversion, EXCLUDE to INCLUDE conversion, ALLOW/BLOCK records, zero-source include reports, per-host source limit exhaustion, EHT host-limit changes, timer expiry, and port-group deletion cleanup.
