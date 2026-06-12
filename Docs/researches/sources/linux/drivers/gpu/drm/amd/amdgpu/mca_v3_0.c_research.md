# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mca_v3_0.c

## Purpose
This file defines MCA v3.0 RAS blocks for MP0, MP1, and MPIO. Each block exposes a RAS error-count query hook that reads a fixed MCA status register base through common AMDGPU MCA helpers.

## Important APIs/data structures
The exported objects are `mca_v3_0_mp0_ras`, `mca_v3_0_mp1_ras`, and `mca_v3_0_mpio_ras`, each a `struct amdgpu_mca_ras_block`. Each embeds an `amdgpu_ras_block_object` with `hw_ops` and `ras_block_match`. The file defines three SMN status addresses: `smnMCMP0_STATUST0`, `smnMCMP1_STATUST0`, and `smnMCMPIO_STATUST0`.

## Control flow
Each query function calls `amdgpu_mca_query_ras_error_count` with the relevant status register base and caller-provided status storage. `mca_v3_0_ras_block_match` validates that a candidate block object matches both the requested RAS block and sub-block index, returning zero on match and `-EINVAL` otherwise.

## Dependencies
Dependencies include `amdgpu_ras.h`, `amdgpu.h`, and `amdgpu_mca.h`. The actual MCA register scan/count logic is delegated to common MCA code rather than implemented locally.

## Integration points
The exported RAS block objects are consumed by ASIC-specific RAS setup code. Their `hw_ops.query_ras_error_count` hooks integrate with AMDGPU RAS reporting paths, while `ras_block_match` integrates with generic RAS block lookup and filtering.

## Risks
The SMN addresses are hard-coded and must match MCA v3.0 hardware. Error-address querying is explicitly unsupported (`query_ras_error_address = NULL`), so callers must not expect address-level diagnostics from these blocks. Block matching depends on correct `ras_comm` initialization elsewhere.

## Test/build signals
Build success confirms RAS and MCA helper APIs are available. Runtime signals include successful RAS error count queries for MP0, MP1, and MPIO and correct block matching in RAS enumeration paths.
