# Research: sources/linux/net/shaper/shaper.c

## Purpose
`shaper.c` implements the kernel-side generic network shaper control plane. It stores per-netdevice shaper hierarchy state, validates and applies generic-netlink get/set/delete/group/capability operations, delegates hardware or driver work to `struct net_shaper_ops`, and manages hierarchy cleanup as netdevices or TX queues change.

## Important APIs/Data Structures
Key data structures are `struct net_shaper_hierarchy` with an xarray of shapers, `struct net_shaper_nl_ctx` for per-netlink-operation binding/device state, `struct net_shaper_binding`, `struct net_shaper_handle`, and `struct net_shaper`. Exported or externally referenced functions include all `net_shaper_nl_*` handlers declared in `shaper_nl_gen.h`, `net_shaper_flush_netdev`, and `net_shaper_set_real_num_tx_queues`.

## Control Flow
Netlink pre-handlers resolve an ifindex to a netdev and either take a reference for read/dump or lock the device for writes. Handles encode scope and id into xarray indexes. Set parses or merges shaper attributes, validates driver capabilities, prepares tentative xarray entries, calls `ops->set`, then publishes valid entries. Delete calls `ops->delete`, removes the xarray entry, and recursively removes childless parent nodes. Group parses a node plus leaf list, validates duplicate leaves and nesting support, optionally allocates a new node id, calls `ops->group`, commits updated leaves/node, and cleans old childless nodes. Capability operations query driver flags by scope. Flush removes all cached shapers for a netdev.

## Dependencies
The implementation depends on generic netlink, netdevice reference and instance locking helpers, xarray allocation, RCU publication/freeing, UAPI `linux/net_shaper.h`, generated policies/family declarations, and driver-provided `net_shaper_ops`.

## Integration Points
`shaper_nl_gen.c` routes generic-netlink commands to these handlers. Netdevice teardown should call `net_shaper_flush_netdev`; TX queue count changes call `net_shaper_set_real_num_tx_queues`. Drivers implement `capabilities`, `set`, `delete`, and optionally `group`.

## Risks
The xarray uses tentative entries without `valid` until driver operations succeed; rollback must remove only unpublished entries. RCU readers require release/acquire validity checks and copied shaper data to avoid races. Grouping mutates parent/leaf counts and can leave stale nodes if cleanup errors are ignored. Queue-scope validation must track `real_num_tx_queues`.

## Test/Build Signals
Tests should exercise netlink get/dump before and after set, unsupported capabilities, invalid handles, node id allocation, grouping/reparenting, delete with children, queue-count shrink cleanup, device unregister flush, and driver operation failures with rollback.
