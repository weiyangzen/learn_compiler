# Research: sources/linux/net/l3mdev/l3mdev.c

## Purpose
This file implements shared helper functions for Layer 3 master devices. It lets routing code discover a master device, map L3 master FIB tables to interface indexes, update flow keys for L3 master routing, and delegate link-scope IPv6 lookups to device-specific operations.

## Important APIs/data structures
`struct l3mdev_handler` stores a `lookup_by_table_id_t` callback per `enum l3mdev_type`, protected by `l3mdev_lock`. Exported APIs include `l3mdev_table_lookup_register()`, `l3mdev_table_lookup_unregister()`, `l3mdev_ifindex_lookup_by_table_id()`, `l3mdev_master_ifindex_rcu()`, `l3mdev_master_upper_ifindex_by_index_rcu()`, `l3mdev_fib_table_rcu()`, `l3mdev_fib_table_by_index()`, `l3mdev_link_scope_lookup()`, `l3mdev_fib_rule_match()`, and `l3mdev_update_flow()`.

## Control flow
Device-specific code registers a table-id lookup callback for an L3 master type. Route and rule code can then resolve table IDs to ifindexes through the handler array. For packet flows, `l3mdev_update_flow()` uses the output interface first, then input interface, to populate `flowi_l3mdev`; if the output interface is itself an L3 master, it clears `flowi_oif` so FIB lookup targets the master table rather than matching the device as an ordinary output interface. FIB rule matching checks `flowi_l3mdev`, fetches the master device, and supplies its table ID to the lookup argument.

## Dependencies
The implementation depends on netdevice L3 master/slave predicates, RCU device lookup, upper-device traversal, `struct l3mdev_ops` callbacks, FIB rules, IPv6 `flowi6` for link-scope lookup, and spinlock protection for the callback registry.

## Integration points
VRF and similar L3 master drivers provide `l3mdev_ops` and may register table lookup handlers. IPv4/IPv6 route lookup, FIB rules, and flow construction call these helpers to route traffic inside the correct L3 domain. `l3mdev_link_scope_lookup()` integrates with IPv6 link-local and multicast route handling.

## Risks
Most helpers rely on callers holding RCU where documented; violating that can expose stale netdevice pointers. The callback registry invokes registered lookup functions while holding a spinlock, so callbacks must not sleep or re-enter registration. `l3mdev_update_flow()` mutates flow fields, so callers must understand that an L3 master output interface may be cleared from `flowi_oif`.

## Test/build signals
Build signals include successful export and linkage with VRF and FIB rule code. Runtime tests should cover master devices, slave devices, nested upper devices, table lookup registration conflicts, route lookup with output and input interfaces, IPv6 link-local routes, and unregistering lookup callbacks.
