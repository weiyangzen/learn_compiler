# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/si.h

## Purpose
`si.h` is the small public interface for the SI common ASIC layer. It exposes SI IP block setup and SRBM selection helpers to neighboring SI-era modules.

## Important APIs/data structures
- `SI_FLUSH_GPU_TLB_NUM_WREG` defines the number of register writes expected by SI GPU TLB flush emission.
- `si_srbm_select(struct amdgpu_device *adev, u32 me, u32 pipe, u32 queue, u32 vmid)` declares the SI SRBM routing helper used by GFX/command paths.
- `si_set_ip_blocks(struct amdgpu_device *adev)` declares the SI ASIC IP block registration entry point implemented in `si.c`.

## Control flow
This header has no executable control flow. Its declarations let SI implementation files and shared AMDGPU setup call into the SI common module during device discovery and command setup.

## Dependencies
The prototypes require `struct amdgpu_device` and `u32` to be visible to includers, normally through AMDGPU core headers included before or alongside this file.

## Integration points
`si_set_ip_blocks` is called by the ASIC discovery/init path to populate the AMDGPU IP block array. `SI_FLUSH_GPU_TLB_NUM_WREG` is consumed by SI DMA ring frame sizing, where the ring must reserve enough dwords for VM flush packets.

## Risks
Because this header is a cross-module contract, mismatches between `SI_FLUSH_GPU_TLB_NUM_WREG` and the actual TLB flush sequence can under-reserve ring space. The unimplemented-in-this-file `si_srbm_select` declaration requires a matching definition elsewhere in the SI/GFX stack.

## Test/build signals
Compile success of SI modules is the primary signal. Runtime coverage appears when SI devices register the expected IP blocks and SDMA VM flushes reserve sufficient ring space without underrun.
