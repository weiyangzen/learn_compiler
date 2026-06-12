# Research: sources/linux/net/devlink/sb.c

## Purpose
`sb.c` implements devlink shared buffer support. It registers shared buffer instances and exposes netlink commands for SB metadata, pools, per-port pool thresholds, TC-to-pool bindings, and occupancy snapshot/max-clear operations.

## Important APIs/Data Structures
- `struct devlink_sb` stores shared buffer index, total size, ingress/egress pool counts, and ingress/egress TC counts.
- Shared buffers live on `devlink->sb_list`.
- Driver `struct devlink_ops` callbacks provide `sb_pool_get/set`, `sb_port_pool_get/set`, `sb_tc_pool_bind_get/set`, occupancy getters, `sb_occ_snapshot`, and `sb_occ_max_clear`.
- Netlink handlers include SB get/dump, pool get/dump/set, port-pool get/dump/set, TC-pool-bind get/dump/set, occupancy snapshot, and max clear.
- Exported APIs include `devl_sb_register()`, `devlink_sb_register()`, `devl_sb_unregister()`, and `devlink_sb_unregister()`.

## Control Flow
SB lookup resolves `DEVLINK_ATTR_SB_INDEX` against `devlink->sb_list`. Helper parsers validate pool index bounds, ingress/egress pool type, threshold type, and TC index bounds for the selected pool type.

SB get/dump serializes static metadata. Pool get/dump calls driver `sb_pool_get()` for each pool and emits pool type, size, threshold type, and cell size. Pool set validates threshold type and size, then calls `sb_pool_set()`.

Port-pool get/dump iterates ports and pools, calls `sb_port_pool_get()`, emits threshold, and optionally appends current/max occupancy from `sb_occ_port_pool_get()`. Set validates threshold and calls `sb_port_pool_set()`.

TC-pool-bind get/dump iterates ports, ingress TCs, and egress TCs, calls `sb_tc_pool_bind_get()`, emits binding and threshold, and optionally appends occupancy from `sb_occ_tc_port_bind_get()`. Set validates pool type, TC index, pool index, and threshold before calling `sb_tc_pool_bind_set()`.

Occupancy snapshot and max clear resolve the SB and call the corresponding device ops if present. Registration allocates and appends a shared buffer object while holding `devlink->lock`; unregister removes and frees it.

## Dependencies
- Includes `devl_internal.h`.
- Uses devlink port xarray iteration for per-port dump commands.
- Depends on Generic Netlink helpers and `devlink_nl_dumpit()` state tracking.
- Relies entirely on driver ops for hardware state reads, writes, and occupancy operations.

## Integration Points
- The generated ops table routes all `DEVLINK_CMD_SB_*` commands here.
- Drivers call registration APIs to publish shared buffers before user space can query pools or bindings.
- Occupancy values are surfaced in pool/binding dumps when driver callbacks support them.
- Port-scoped SB commands depend on `devlink_nl_pre_doit_port` populating `info->user_ptr[1]`.

## Risks
- Pool and TC indexes are validated against registered counts; incorrect driver registration counts can hide valid hardware entries or permit invalid requests.
- Dump indexing flattens nested loops over SBs, ports, pools, and TCs; off-by-one changes can duplicate or skip entries across multipart dumps.
- Some fill helpers return driver errors directly but treat `-EOPNOTSUPP` as absence in dump paths.
- Set operations do not update local cached state because state is driver-owned; subsequent gets depend on driver callbacks reflecting the change.
- Occupancy snapshot/max clear require ops support and otherwise return `-EOPNOTSUPP`.

## Test/Build Signals
- Build signals include exported symbol resolution and callback prototype compatibility.
- Netlink tests should cover SB get/dump, pool bounds, pool type validation, threshold type validation, port-pool and TC-bind get/dump over multiple ports, unsupported ops behavior, and occupancy fields when supported.
- Driver tests should verify registration duplicate rejection, unregister cleanup, and snapshot/max-clear side effects on occupancy reporting.
