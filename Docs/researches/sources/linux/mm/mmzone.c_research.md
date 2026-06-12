# Research: sources/linux/mm/mmzone.c

## Purpose

`mmzone.c` contains small but central helpers for walking memory nodes and zones, selecting usable zones from zonelists, initializing LRU vectors, and exchanging a folio's last CPU/pid placement hint for NUMA balancing. It supports allocator traversal and reclaim/LRU setup rather than implementing allocation itself.

## Important APIs/Data Structures

- Node iteration helpers: `first_online_pgdat()` and `next_online_pgdat()`.
- Zone iteration helpers: `next_zone()` and `__next_zones_zonelist()`.
- LRU initialization: `lruvec_init()`.
- NUMA balancing helper under configuration: `folio_xchg_last_cpupid()`.
- Core structures include `struct pglist_data`, `struct zone`, `struct zoneref`, `struct zonelist`, `struct lruvec`, `struct folio`, `nodemask_t`, and `enum zone_type`.

## Control Flow

`first_online_pgdat()` returns the `NODE_DATA()` for the first online node. `next_online_pgdat()` advances from the current node id with `next_online_node()` and returns `NULL` when there are no more online nodes.

`next_zone()` advances within `pgdat->node_zones` until the last zone in the node, then moves to the first zone of the next online `pgdat`. This is the helper behind zone iteration macros.

`__next_zones_zonelist()` walks a zoneref array until it finds a zone with index at or below the requested `highest_zoneidx` and, if a nodemask was supplied, a zone whose node is included in that nodemask. Without NUMA, `zref_in_nodemask()` always accepts the zone.

`lruvec_init()` clears the `lruvec`, initializes the LRU spinlock, initializes zswap and multi-gen LRU state, initializes all LRU list heads, and then poisons the unevictable LRU list head with `list_del()` because unevictable pages are not actually queued there.

`folio_xchg_last_cpupid()` atomically replaces the cpupid bits stored in `folio->flags.f` using a compare-exchange loop and returns the old value. It is compiled only when NUMA balancing stores last-cpupid outside dedicated page flags.

## Dependencies

This file depends on `linux/mm.h`, `linux/mmzone.h`, node online masks, zonelist helper macros, LRU list definitions, zswap LRU state, multi-gen LRU initialization, and folio flag layout. NUMA behavior is conditional on `CONFIG_NUMA`, `CONFIG_NUMA_BALANCING`, and `LAST_CPUPID_NOT_IN_PAGE_FLAGS`.

## Integration Points

The node and zone helpers are used by allocator and reclaim iteration macros such as `for_each_zone()` and zonelist scanning. `lruvec_init()` is part of memory node, memcg, or lruvec setup and prepares data structures consumed by reclaim, page aging, unevictable tracking, zswap, and multi-gen LRU. `folio_xchg_last_cpupid()` integrates with NUMA balancing decisions that track where folios were last accessed.

## Risks

- Zone iteration assumes valid `zone_pgdat` and array ordering inside `node_zones`.
- `__next_zones_zonelist()` relies on a sentinel zoneref with no zone; malformed zonelists could walk past valid memory.
- The unevictable LRU list is intentionally poisoned, so code that incorrectly tries to list-manipulate it should crash quickly.
- The cpupid exchange must preserve unrelated folio flag bits; the mask/shift compare-exchange loop is the guard against lost updates.

## Test/Build Signals

Build signals include NUMA and non-NUMA configurations, NUMA balancing with and without `LAST_CPUPID_NOT_IN_PAGE_FLAGS`, zswap, and multi-gen LRU. Runtime signals include successful boot-time zone iteration, allocator zonelist scans respecting nodemasks and highest zone index, reclaim using initialized lruvec locks/lists, and NUMA balancing updates without folio flag corruption.
