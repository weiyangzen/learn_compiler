# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc24.h

## Purpose
`soc24.h` exposes the SOC24 common IP block and GRBM selection helper.

## Important APIs/Data Structures
The header declares `soc24_common_ip_block` and `soc24_grbm_select(struct amdgpu_device *adev, u32 me, u32 pipe, u32 queue, u32 vmid)`.

## Control Flow
There is no executable control flow. Including code uses the exported block during IP-block setup and calls the GRBM helper before register access that must target a specific ME, pipe, queue, or VMID.

## Dependencies
The declarations require AMDGPU device types from surrounding includes. The implementation depends on SOC15-style register offset macros and GC 12 register definitions.

## Integration Points
This header is the narrow public interface between SOC24 common code and other AMDGPU components that need to register the common block or select GRBM context.

## Risks
The helper has no XCC selector, so it should not be substituted for helpers that operate on multi-XCC RLC shadow paths. Prototype drift against `soc24.c` would break builds quickly.

## Test/Build Signals
Build validation is through successful references to `soc24_common_ip_block` and `soc24_grbm_select()`. Runtime validation is indirect through SOC24 initialization and GRBM-indexed register operations.
