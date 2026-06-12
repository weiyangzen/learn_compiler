# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.h

## Purpose
This header declares the shared Spectrum ACL TCAM interface. It defines the generic TCAM state, profile callbacks used by the generic ACL layer, C-TCAM and A-TCAM region/chunk/entry contracts, ERP mask/delta APIs, Bloom filter APIs, and lifecycle functions for TCAM, A-TCAM, ERP, and Bloom filter components.

## Important APIs/Data Structures
`struct mlxsw_sp_acl_tcam` owns region/group ID allocators, group limits, rehash lock/list, and backend-private storage. `struct mlxsw_sp_acl_profile_ops` is the ruleset/rule vtable consumed by `spectrum_acl.c`. `struct mlxsw_sp_acl_tcam_region` describes a hardware ACL/TCAM region and its key info.

C-TCAM types are `mlxsw_sp_acl_ctcam_region`, `mlxsw_sp_acl_ctcam_chunk`, `mlxsw_sp_acl_ctcam_entry`, and `mlxsw_sp_acl_ctcam_region_ops`. A-TCAM types are `mlxsw_sp_acl_atcam`, `mlxsw_sp_acl_atcam_region`, `mlxsw_sp_acl_atcam_chunk`, and `mlxsw_sp_acl_atcam_entry`. ERP declarations expose masks, deltas, rehash hints, and region/global init. Bloom filter declarations expose generation-specific index ops and entry add/delete/init/fini.

## Control Flow
The header itself has no executable flow, but it describes the layering: `spectrum_acl.c` calls TCAM profile ops; `spectrum_acl_tcam.c` creates regions/chunks/entries through hardware TCAM ops; A-TCAM may embed C-TCAM and use ERP/Bloom APIs; C-TCAM uses parman-backed entries; ERP provides mask aggregation and rehash hints; Bloom filter tracks per-bank hardware bits.

Inline helpers convert between embedded C-TCAM and A-TCAM objects and expose a C-TCAM entry offset from the parman item index.

## Dependencies
The header includes Linux list, parman, and IDR/IDA-related declarations, plus `reg.h`, `spectrum.h`, and `core_acl_flex_keys.h`. It depends on register constants for buffer sizes and key lengths, Spectrum device types, and AFK key information.

## Integration Points
All listed ACL TCAM implementation files include this header. It is the main local contract between generic ACL management, TCAM orchestration, A-TCAM, C-TCAM, ERP, Bloom filter, and hardware-generation TCAM backends.

## Risks
Structure layout and private flexible-array tails are ownership contracts; backend private sizes must match allocations in `spectrum_acl_tcam.c`. The A-TCAM entry hash key intentionally excludes delta bits after clearing, so callers must follow the declared ERP/delta sequence. Region type and mask-length constants must match hardware register encodings. Misuse of embedded container helpers would dispatch an entry to the wrong path.

## Test/Build Signals
Build signals are strong because any prototype mismatch across ACL TCAM components fails compilation. Runtime signals include successful creation of C-TCAM/A-TCAM regions, correct ERP and Bloom filter lifecycle, valid region ID/group ID management, and clean teardown without warnings from implementation files that consume these declarations.
