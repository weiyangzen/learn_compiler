# Research: sources/linux/include/trace/events/mlxsw.h

## Purpose
`mlxsw.h` defines mlxsw Spectrum ACL TCAM tracepoints for ATCAM spill, virtual region rehash, migration, migration end, and rollback failure.

## Important APIs/data structures
- `TRACE_SYSTEM` is `mlxsw`.
- Trace events: `mlxsw_sp_acl_atcam_entry_add_ctcam_spill`, `mlxsw_sp_acl_tcam_vregion_rehash`, `mlxsw_sp_acl_tcam_vregion_migrate`, `mlxsw_sp_acl_tcam_vregion_migrate_end`, `mlxsw_sp_acl_tcam_vregion_rehash_rollback_failed`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events carry mlxsw instance pointer plus ACL region or virtual-region pointers.

## Control flow
mlxsw ACL code emits events when TCAM regions spill, rehash, migrate, complete migration, or fail rollback.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads come from mlxsw Spectrum ACL/TCAM internals.

## Integration points
Used by Mellanox/NVIDIA Spectrum switch driver diagnostics for ACL hardware resource management.

## Risks
Pointer-only payloads require correlating with driver debug state; events are specialized to mlxsw ACL internals.

## Test/build signals
Build signal is mlxsw tracepoint compatibility; runtime signal is `events/mlxsw/*` while programming ACL rules under TCAM pressure.
