# Research: sources/linux/net/ceph/osdmap.c

## Purpose

This file owns client-side Ceph OSD map decoding, incremental map application, CRUSH map handling, pool metadata, placement-group mapping, object locator helpers, and CRUSH locality parsing. It turns monitor-supplied OSD map payloads into in-kernel routing state and answers "which OSDs should serve this object/PG?" for the OSD client.

## Important APIs and Data Structures

- `ceph_osdmap_alloc()`, `ceph_osdmap_destroy()`, `ceph_osdmap_decode()`, and `osdmap_apply_incremental()` manage full OSD map lifecycle and incremental updates.
- Pool lookup APIs include `ceph_pg_pool_by_id()`, `ceph_pg_pool_name_by_id()`, `ceph_pg_poolid_by_name()`, and `ceph_pg_pool_flags()`.
- Object and locator helpers include `ceph_oloc_copy()`, `ceph_oloc_destroy()`, `ceph_oid_copy()`, `ceph_oid_printf()`, `ceph_oid_aprintf()`, and `ceph_oid_destroy()`.
- Placement APIs include `ceph_object_locator_to_pg()`, `__ceph_object_locator_to_pg()`, `ceph_pg_to_up_acting_osds()`, `ceph_pg_to_primary_shard()`, and `ceph_pg_to_acting_primary()`.
- Change-detection helpers include `ceph_pg_is_split()`, `ceph_is_new_interval()`, and `ceph_osds_changed()`.
- CRUSH locality APIs include `ceph_parse_crush_location()`, `ceph_compare_crush_locs()`, `ceph_clear_crush_locs()`, and `ceph_get_crush_locality()`.
- Core data structures are `struct ceph_osdmap`, `struct crush_map`, `struct ceph_pg_pool_info`, `struct ceph_pg_mapping`, `struct ceph_osds`, `struct ceph_pg`, `struct ceph_spg`, `struct ceph_object_id`, and `struct ceph_object_locator`.

## Control Flow

Full map decoding starts with wrapper/client-data version detection, then reads fsid, epoch, timestamps, pools, pool names, flags, max OSD count, OSD state/weight/address arrays, temporary PG mappings, primary affinity, CRUSH data, and upmap state. `osdmap_set_max_osd()` resizes per-OSD arrays and initializes new entries, while `osdmap_set_crush()` swaps in a decoded CRUSH map and seeds the CRUSH workspace manager.

Incremental application verifies that the incoming epoch is exactly `map->epoch + 1`, optionally replaces the map if a full map is embedded, applies new CRUSH and flags/max values, increments the local epoch, decodes new and removed pools, and then applies OSD weight/state/address changes in a deliberately reordered sequence. The code decodes `new_up_client`, `new_state`, and `new_weight` from their encoded order but applies weight first, then state, then addresses, because state changes can clear OSD existence and addresses. It then updates pg_temp, primary_temp, primary affinity, erasure profile skips, and upmap entries.

Placement flow starts by hashing an object id, or namespace plus object id, into a raw PG seed. The raw PG is reduced with stable modulo to actual PG and placement seed values. `pg_to_raw_osds()` finds the CRUSH rule for the pool, executes `crush_do_rule()` with pooled CRUSH workspace state, and filters nonexistent OSDs. `apply_upmap()` applies explicit upmap and upmap_items overrides. `raw_to_up_osds()` removes down OSDs and chooses an up primary. `apply_primary_affinity()` can reject candidate primaries probabilistically. `get_temp_osds()` applies pg_temp and primary_temp. `ceph_pg_to_up_acting_osds()` combines these steps and returns both up and acting sets.

CRUSH decode flow builds buckets, rules, names, tunables, optional class maps, and choose-arg maps from the encoded payload, then finalizes the map. Workspace management keeps reusable `struct crush_work` objects on idle lists and allocates/waits as needed around CRUSH rule execution.

## Dependencies

The file depends on Ceph decode macros, stable hash helpers, string intern helpers, CRUSH core routines (`crush_do_rule`, `crush_find_rule`, `crush_destroy`, hash functions), kernel rbtrees, lists, mutexes, wait queues, and memory allocation helpers. It shares object locator/string lifetime rules with `string_table.c` and supplies map/placement services to `osd_client.c`.

## Integration Points

`osd_client.c` uses this file to find pools, route object requests to acting primaries or read replicas, detect PG interval changes after map updates, handle full/pool flags, select localized replicas, and calculate primary shards for backoff and linger state. Monitor client code supplies full and incremental map messages that are decoded here. Higher-level Ceph filesystem code uses object locator and object id helpers when constructing OSD requests.

## Risks

The decode paths are high risk because they parse monitor-supplied binary data with many version-dependent sections; pointer bounds and length checks must remain complete. Incremental maps must be applied in the exact semantic order or OSD existence, address, and weight state can become inconsistent. Placement behavior depends on stable hashing, `pg_num`/`pgp_num` masks, pool flags, and CRUSH rules; small math changes can remap data. Temporary mappings and upmap entries are stored in rbtrees and must be replaced or freed correctly to avoid stale routing. CRUSH workspace waits and map replacement require careful locking by callers so routing does not race with map destruction.

## Test and Build Signals

Build signals include successful compilation against CRUSH, Ceph decode, rbtree, and exported symbol users. Runtime signals include successful full OSD map decode at mount/connect time, monotonic incremental epoch application, correct request remapping after OSD up/down and pool changes, no corrupt-map hex dumps for valid monitor messages, expected acting/up sets for representative replicated and erasure-coded pools, and successful CRUSH locality decisions when `crush_location` options are configured.
