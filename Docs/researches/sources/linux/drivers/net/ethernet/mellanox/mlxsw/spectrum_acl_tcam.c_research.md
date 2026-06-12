# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.c

## Purpose
This file is the generic ACL TCAM orchestration layer. It manages hardware ACL region and group IDs, virtual groups/regions/chunks/entries, priority ordering, region allocation/enabling, binding to ports, periodic A-TCAM rehashing, devlink control for rehash interval, and profile operations for flower and multicast-router ACL users.

## Important APIs/Data Structures
`struct mlxsw_sp_acl_tcam` stores ID allocators, resource limits, the rehash interval, and the active rehashable vregion list. Internal objects include hardware `group`, virtual `vgroup`, rehash context, virtual `vregion`, hardware `chunk`, virtual `vchunk`, hardware `entry`, and virtual `ventry`.

Public APIs are `mlxsw_sp_acl_tcam_priv_size`, `mlxsw_sp_acl_tcam_init`, `mlxsw_sp_acl_tcam_fini`, `mlxsw_sp_acl_tcam_priority_get`, and `mlxsw_sp_acl_tcam_profile_ops`. Important profile ops tables are the flower profile and MR profile, each implementing ruleset add/delete/bind/group-id and rule add/delete/action/activity callbacks.

## Control Flow
TCAM init registers the devlink rehash interval parameter when supported, reads ACL region/group resource limits, initializes ID allocators, caps group size, and calls device-specific TCAM ops init. Ruleset creation creates a virtual group, stores pattern/template usage, and initializes the group hash. Rule add gets or creates a virtual chunk at the rule priority and element usage, which may create a virtual region and hardware region. Hardware region creation allocates an ID, associates it, allocates hardware TCAM space through `PTAR`, enables it through `PACL`, and initializes backend-private region state.

Virtual regions hold chunks sorted by priority and are attached to hardware groups sorted by effective priority. Entry add delegates to device TCAM ops, which can use C-TCAM or A-TCAM. Rehash work periodically asks backend ops for hints, creates a second region with those hints, attaches it next to the old region, migrates chunks and entries under a credit budget, rolls back on failure, then detaches and destroys the old region.

Flower rulesets bind/unbind groups to ingress or egress ports through `PPBT` and support activity reads. MR rulesets pre-create a chunk so the multicast router can bind to an existing group ID; MR action replacement is supported, but activity always reports inactive.

## Dependencies
The file depends on Linux IDA, rhashtable, list, mutex, delayed work, devlink params, tracepoints, Spectrum resources, AFK key-info selection, register packers for `PAGT`, `PPBT`, `PTAR`, and `PACL`, and hardware-specific TCAM ops selected in `mlxsw_sp->acl_tcam_ops`.

## Integration Points
`spectrum_acl.c` delegates ruleset/rule operations to the profile ops defined here. `spectrum2_mr_tcam.c` uses the MR profile group ID for multicast router binding. Hardware-generation TCAM backends provide region association, region/chunk/entry ops, activity get, and optional rehash hints. A-TCAM/ERP provide rehash hints and region-private migration behavior.

## Risks
Priority conversion depends on `KVD_SIZE` and reverses software priority into hardware priority; out-of-range priorities fail. Vregion splitting for a priority range whose element usage no longer fits is explicitly unsupported. Rehash migration has complex rollback and interruption state; bugs can leave entries split across old/new chunks or regions. Group region count is capped by hardware and by `MLXSW_REG_PAGT_ACL_MAX_NUM`. Devlink interval changes must coordinate with delayed work cancellation under `tcam->lock`.

## Test/Build Signals
Build signals include successful compilation with devlink, AFK, TCAM backend ops, and profile consumers. Runtime signals include correct TC flower offload add/delete/bind/unbind behavior, multicast router group pre-creation, successful `PAGT` updates as regions are attached/detached, no rehash rollback failures in logs, devlink `acl_region_rehash_interval` validation, and clean TCAM fini with backend resources released.
