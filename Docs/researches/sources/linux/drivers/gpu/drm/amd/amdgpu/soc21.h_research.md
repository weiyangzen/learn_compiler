# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc21.h

## Purpose
`soc21.h` exposes the SOC21 common IP block and GRBM selection helper to the rest of AMDGPU.

## Important APIs/Data Structures
It declares `soc21_common_ip_block` and `soc21_grbm_select(struct amdgpu_device *adev, u32 me, u32 pipe, u32 queue, u32 vmid)`.

## Control Flow
The header contains no control flow. Runtime selection happens in users that add `soc21_common_ip_block` to a device's IP-block list or call `soc21_grbm_select()` before queue/ME/pipe-specific register access.

## Dependencies
The declarations require `struct amdgpu_device` and fixed-width integer types to be visible from including files. The implementation depends on SOC15 register macros and GC 11 register definitions.

## Integration Points
SOC21 ASIC setup code exports this header to other GFX or device discovery code that must select GRBM context or register the common block.

## Risks
The GRBM selector has no XCC parameter, unlike SOC15 and SOC v1 variants, so callers must use the SOC21 helper only on matching hardware paths. Mismatched use can direct register writes to the wrong context.

## Test/Build Signals
Build failures would show as unresolved `soc21_common_ip_block` or prototype mismatches. Runtime validation comes from successful SOC21 IP block registration and GRBM-indexed register access.
