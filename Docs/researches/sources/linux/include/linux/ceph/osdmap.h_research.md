# Research: sources/linux/include/linux/ceph/osdmap.h

## Purpose
Defines the decoded OSD map model and mapping helpers that translate object locators into placement groups and acting/up OSD sets.

## Important APIs/Data Structures
- `struct ceph_pg` and `ceph_spg` identify raw and shard-specific placement groups.
- `struct ceph_pg_pool_info` stores pool type, size, pg counts/masks, tiers, flags, and name.
- `struct ceph_object_locator` and `ceph_object_id` identify object placement inputs.
- `struct ceph_osdmap` stores epoch, flags, OSD state/weights/addresses, remap rbtrees, pool tree, and CRUSH map/workspace manager.
- Mapping APIs include `ceph_object_locator_to_pg()`, `ceph_pg_to_up_acting_osds()`, `ceph_pg_to_primary_shard()`, and pool lookup helpers.

## Control Flow
Monitor-delivered full or incremental maps are decoded into `ceph_osdmap`. Request code converts object id and locator to a raw PG, applies pool and CRUSH/remap state, derives up/acting sets and primary, then routes OSD requests. Incremental maps update the existing map by epoch.

## Dependencies
Includes rbtree, Ceph `types.h`, `decode.h`, and CRUSH map definitions.

## Integration Points
The OSD client owns the current `ceph_osdmap`; monitor client fetches updates; RADOS request targeting depends on object ids, locators, pool flags, and CRUSH locality parsing.

## Risks
Incorrect decode length/version handling can corrupt cluster state. Pool type assumptions in `ceph_can_shift_osds()` BUG on unknown types. OSD array access must respect `max_osd`. Object id storage switches between inline and allocated names, so copy/destroy rules matter.

## Test/Build Signals
Build signals include CRUSH or decode dependency failures. Runtime tests should cover full map decode, incremental application, pool lookup by id/name, object-to-PG mapping, remap/upmap handling, split detection, and CRUSH locality parsing.
