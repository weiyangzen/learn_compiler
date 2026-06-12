# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.h

## Purpose
`soc_v1_0.h` exposes the common IP block and public helpers for SOC v1.0 initialization, GRBM selection, XCC/MID register normalization, and extended SMN address encoding.

## Important APIs/Data Structures
It declares `soc_v1_0_common_ip_block`, `soc_v1_0_grbm_select()`, `soc_v1_0_init_soc_config()`, `soc_v1_0_normalize_xcc_reg_range()`, `soc_v1_0_mid1_reg_range()`, `soc_v1_0_normalize_xcc_reg_offset()`, `soc_v1_0_normalize_reg_offset()`, and `soc_v1_0_encode_ext_smn_addressing()`.

## Control Flow
The header has no direct control flow. Users call `soc_v1_0_init_soc_config()` before later IP mapping and use normalization helpers when translating register offsets across XCC and MID address spaces.

## Dependencies
The declarations require AMDGPU device definitions and fixed-width integer types. The implementation depends on SOC15 macros, AMDGPU IP map/XCP code, and generated GC/MP register headers.

## Integration Points
This header is consumed by device setup code and register access paths that need SOC v1.0 topology-aware behavior. The `soc_v1_0_common_ip_block` declaration allows the common block to be added to the IP-block table.

## Risks
The normalization helpers are only meaningful for the register ranges encoded in `soc_v1_0.c`; using them on unrelated hardware can incorrectly collapse offsets. The GRBM helper includes an `xcc_id`, so callers must provide the correct XCC context.

## Test/Build Signals
Build validation comes from matching prototypes and link-time resolution. Runtime signals include correct SOC config initialization, valid XCP partition resource mapping, and expected normalized register offsets.
