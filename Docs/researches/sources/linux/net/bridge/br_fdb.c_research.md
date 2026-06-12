# Research: sources/linux/net/bridge/br_fdb.c

## Purpose
`br_fdb.c` implements the bridge forwarding database (FDB): allocation, hashing, learning, ageing, netlink/legacy dumps, local/static entry management, bulk flush, external learning, and switchdev/offload state updates. It is the authoritative mapping from `(MAC address, VLAN ID)` to a bridge port or to the bridge device itself.

## Important APIs and Data Structures
- `br_fdb_init()` / `br_fdb_fini()` create and destroy the `net_bridge_fdb_entry` slab cache.
- `br_fdb_hash_init()` / `br_fdb_hash_fini()` initialize the per-bridge `rhashtable` keyed by `struct net_bridge_fdb_key`.
- Lookup and export APIs include `br_fdb_find_rcu()`, `br_fdb_find_port()`, `br_fdb_dump()`, `br_fdb_get()`, and legacy `br_fdb_fillbuf()`.
- Mutation APIs include `br_fdb_add_local()`, `br_fdb_update()`, `br_fdb_add()`, `br_fdb_delete()`, `br_fdb_delete_bulk()`, `br_fdb_delete_by_port()`, and `br_fdb_flush()`.
- Switchdev/external-learn APIs include `br_fdb_external_learn_add()`, `br_fdb_external_learn_del()`, `br_fdb_offloaded_set()`, and `br_fdb_clear_offload()`.
- Key flags on `struct net_bridge_fdb_entry` include `BR_FDB_LOCAL`, `BR_FDB_STATIC`, `BR_FDB_ADDED_BY_USER`, `BR_FDB_ADDED_BY_EXT_LEARN`, `BR_FDB_OFFLOADED`, `BR_FDB_STICKY`, `BR_FDB_LOCKED`, `BR_FDB_NOTIFY`, and `BR_FDB_DYNAMIC_LEARNED`.

## Control Flow
- Learned source addresses enter through `br_fdb_update()`, normally from ingress processing. Existing dynamic entries refresh `updated`; roaming changes `dst` unless the entry is sticky, clears external/locked state as appropriate, and emits notifications.
- New entries are created by `fdb_create()`, inserted into both the rhashtable and bridge FDB hlist, and counted against `br->fdb_max_learned` when dynamically learned.
- Local address changes go through `br_fdb_changeaddr()` and `br_fdb_change_mac_address()`, which delete stale local entries and create VLAN-specific local entries unless `BROPT_FDB_LOCAL_VLAN_0` is active.
- Ageing is handled by `br_fdb_cleanup()`: static and externally learned entries do not expire, while ordinary dynamic entries are deleted after `hold_time()`. Activity notification entries can be marked inactive instead of deleted.
- Netlink `RTM_NEWNEIGH` flows through `br_fdb_add()` and `__br_fdb_add()`, while `RTM_DELNEIGH` flows through `br_fdb_delete()`. Bulk delete builds a `br_fdb_flush_desc` from NDM state/flags masks and optional VLAN/ifindex.

## Dependencies
- Uses `rhashtable`, RCU hlist traversal, `br->hash_lock`, delayed work, slab allocation, and rtnetlink neighbour messages.
- Calls bridge VLAN helpers (`br_vlan_group`, `nbp_vlan_group`, `br_vlan_find`, `br_vlan_should_use`) to replicate or validate VLAN-scoped entries.
- Calls switchdev notification helpers (`br_switchdev_fdb_notify`) and device unicast filter helpers (`dev_uc_add`, `dev_uc_del`) for static/local entries.
- Uses bridge tracing and notification helpers such as `trace_br_fdb_update()`, `trace_fdb_delete()`, and `rtnl_notify()`.

## Integration Points
- `br_input.c` learns source MACs and looks up destination MACs through this file.
- `br_forward.c` consumes the selected destination port in `struct net_bridge_fdb_entry`.
- `br_if.c` creates and removes local entries when ports are added, removed, or their addresses change.
- `br_ioctl.c` uses `br_fdb_fillbuf()` for the deprecated bridge control ABI.
- Switchdev drivers synchronize hardware-learned and offloaded entries through the external-learn and offload APIs.

## Risks
- Concurrency is split between RCU read-side lookup and `br->hash_lock` mutation; new callers must respect comments such as "requires bridge hash_lock" and RCU assertions.
- Local FDB entries can represent either a port or the bridge device (`dst == NULL`), so filtering and dump code must preserve that distinction.
- VLAN expansion when no VID is supplied can partially fail after earlier VLAN entries were created.
- Dynamic learned accounting depends on setting and clearing `BR_FDB_DYNAMIC_LEARNED` exactly once per entry lifetime.
- Locked/MAB and external-learn semantics reject certain transitions; bypassing the existing helpers could weaken port security.

## Test and Build Signals
- Build coverage requires bridge, rtnetlink neighbour, VLAN, and switchdev configurations.
- Runtime signals include correct `bridge fdb show`, `bridge fdb add/del/flush/get`, VLAN-scoped local entry behavior, FDB ageing, roaming, locked-port MAB learning, and switchdev offload flag updates.
- Legacy compatibility can be checked through callers of `br_fdb_fillbuf()` in bridge ioctls.
