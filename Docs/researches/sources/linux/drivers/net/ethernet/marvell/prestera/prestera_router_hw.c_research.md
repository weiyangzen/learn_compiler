# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_router_hw.c

## Purpose
`prestera_router_hw.c` implements the Prestera router hardware object cache and programming layer. It owns software lifetimes for virtual routers, router interfaces, nexthop neighbors, nexthop groups, and FIB nodes, then maps those objects to Prestera hardware calls for VR, RIF, nexthop, and LPM operations.

## Important APIs and Data Structures
- Public lifecycle: `prestera_router_hw_init()` initializes neighbor, nexthop-group, and FIB rhashtables plus VR/RIF lists; `prestera_router_hw_fini()` destroys FIB nodes and warns if VR/RIF lists are not empty.
- RIF API: `prestera_rif_entry_find()`, `prestera_rif_entry_create()`, and `prestera_rif_entry_destroy()` manage `struct prestera_rif_entry` objects and call `prestera_hw_rif_create()`/`prestera_hw_rif_delete()`.
- Neighbor API: `prestera_nh_neigh_find()`, `prestera_nh_neigh_get()`, `prestera_nh_neigh_put()`, `prestera_nh_neigh_set()`, and `prestera_nh_neigh_util_hw_state()` manage `struct prestera_nh_neigh` entries keyed by `struct prestera_nh_neigh_key`.
- FIB API: `prestera_fib_node_find()`, `prestera_fib_node_create()`, and `prestera_fib_node_destroy()` manage `struct prestera_fib_node` entries keyed by `struct prestera_fib_key`.
- Private objects include refcounted `struct prestera_vr` and `struct prestera_nexthop_group`; nexthop groups hold up to `PRESTERA_NHGR_SIZE_MAX` neighbor keys and back-pointers through embedded `prestera_nh_neigh_head` list nodes.
- Rhashtable parameters key `fib_ht`, `nh_neigh_ht`, and `nexthop_group_ht` by embedded key fields and store nodes through `rhash_head`.

## Control Flow
Initialization constructs the three lookup tables and resets router object lists. RIF creation normalizes the interface key, obtains or creates a VR for the route table ID, calls hardware RIF creation, then links the RIF into the router list.

Neighbor objects are created lazily and destroyed only when no nexthop group references them. A neighbor update walks all attached nexthop groups and reprograms each group with current `prestera_neigh_info` values.

Nexthop group creation copies the key, gets each valid neighbor key, links the group into each neighbor's notification list, creates a hardware group, writes hardware nexthop entries, inserts the group into the hashtable, and clears the cached hardware activity bit. Destruction reverses the list links, puts neighbors, deletes the hardware group, and frees the group.

FIB node creation gets a VR, maps the requested FIB action to a hardware group ID (`PRESTERA_NHGR_UNUSED` for trap, `PRESTERA_NHGR_DROP` for drop, or a real nexthop group for unicast), calls `prestera_hw_lpm_add()`, and inserts the node into `fib_ht`. Destruction removes the LPM entry, releases action objects, releases the VR, removes the hash node, and frees memory.

## Dependencies
- Kernel containers and lifetime utilities: `rhashtable`, `list_head`, `refcount_t`, `jiffies`, and memory allocation helpers.
- Prestera core state in `struct prestera_switch` and `sw->router`.
- Hardware APIs from `prestera_hw.h`: VR create/delete, RIF create/delete, nexthop group create/delete, nexthop entries set, nexthop group block state read, and LPM add/delete.
- Prestera interface and ACL/router types from `prestera.h`, `prestera_router_hw.h`, and `prestera_acl.h`.

## Integration Points
- Higher-level router and neighbor management code can use the public functions to materialize Linux routing state in Prestera hardware.
- RIF entries are entry points into hardware VRs and are keyed by Prestera interface shape.
- Neighbor changes propagate to every nexthop group that references the neighbor, keeping ECMP/group hardware entries synchronized.
- FIB nodes bridge kernel route table IDs and prefixes to Prestera LPM entries.

## Risks
- `prestera_router_hw_init()` returns `0` even on the `err_nh_neigh_ht_init` path, so a failed first rhashtable initialization may be reported as success.
- `prestera_rif_entry_find()` builds a normalized lookup key `lk` but compares the input key `k` against stored keys, which weakens the intended key normalization.
- LPM add/delete uses `key.addr.u.ipv4`, so IPv6-shaped `prestera_ip_addr` keys are not actually programmed here.
- Nexthop group and neighbor lifetime depends on list membership rather than a neighbor refcount; incorrect list maintenance can leak or prematurely destroy neighbors.
- `prestera_nh_neigh_util_hw_state()` caches hardware activity with an anti-jitter window, so callers may see stale active state for a bounded time.

## Test and Build Signals
- Compile coverage should include this file with router support enabled and must resolve all Prestera hardware symbols and router data fields in `struct prestera_switch`.
- Unit-style fault injection around rhashtable and hardware call failures would exercise the unwind paths in router, RIF, nexthop group, and FIB creation.
- Runtime signals include successful route/RIF/nexthop offload, no `WARN_ON()` hits during `prestera_router_hw_fini()`, and no `pr_err()` messages for unsupported FIB type or nexthop hardware-state reads.
