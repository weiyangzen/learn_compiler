# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_ctcam.c

## Purpose
This file implements the conventional TCAM (C-TCAM) entry placement layer. It uses `parman` to maintain priority-ordered TCAM slots, resizes and moves hardware regions as needed, writes entries through `PTCE2`, and provides the C-TCAM fallback path used directly by TCAM ops and indirectly by A-TCAM spills.

## Important APIs/Data Structures
The key public APIs are `mlxsw_sp_acl_ctcam_region_init`, `mlxsw_sp_acl_ctcam_region_fini`, `mlxsw_sp_acl_ctcam_chunk_init`, `mlxsw_sp_acl_ctcam_chunk_fini`, `mlxsw_sp_acl_ctcam_entry_add`, `mlxsw_sp_acl_ctcam_entry_del`, and `mlxsw_sp_acl_ctcam_entry_action_replace`.

`struct mlxsw_sp_acl_ctcam_region` owns a `parman` instance, region ops, and parent TCAM region. `struct mlxsw_sp_acl_ctcam_chunk` wraps `parman_prio`, and `struct mlxsw_sp_acl_ctcam_entry` wraps a `parman_item`. Region ops let hardware-specific code account for mask insertion/removal outside this generic placement layer.

## Control Flow
Region init creates a `parman` instance configured with base count 16, resize step 16, and LSORT ordering. Chunk init registers a priority with parman. Entry add reserves a parman item in the chunk priority, encodes key and mask from AFK into `PTCE2`, calls region ops to insert mask bookkeeping, copies the first action set into the TCAM payload, and writes the register. On error it removes mask bookkeeping and the parman item. Delete writes a disabled `PTCE2` entry, removes mask bookkeeping, and releases the parman item.

## Dependencies
The file depends on Linux `parman`, Spectrum register packers for `PTAR`, `PRCR`, and `PTCE2`, AFK encoding, AFA first action set extraction, and TCAM region definitions from `spectrum_acl_tcam.h`.

## Integration Points
A-TCAM embeds a C-TCAM region for spillover rules. The TCAM orchestration layer creates chunks and entries through hardware-specific ops that may resolve to this file. Region-specific mask accounting is supplied by the TCAM backend through `struct mlxsw_sp_acl_ctcam_region_ops`.

## Risks
Priority placement and movement are delegated to parman; incorrect resize or move writes could corrupt ordering. `new_count` is checked against `ACL_MAX_TCAM_RULES`, so missing or wrong resource values can block growth. Action replacement uses `rulei->priority` directly rather than recomputing fill-up priority, matching current caller expectations but making priority semantics important.

## Test/Build Signals
Build signals include successful linkage against parman and register packers. Runtime signals include region resize/move activity without errors, correct priority ordering after insertions and deletions, successful C-TCAM spill insertion from A-TCAM, and action replacement through `PTCE2` update writes.
