# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v12_1.h

## Purpose
This header exposes the GMC v12.1 helper entry points used to install function tables and initialize VRAM information.

## Important APIs/data structures
The declarations are `gmc_v12_1_set_gmc_funcs(struct amdgpu_device *adev)`, `gmc_v12_1_set_irq_funcs(struct amdgpu_device *adev)`, and `gmc_v12_1_init_vram_info(struct amdgpu_device *adev)`.

## Control flow
The header has no runtime flow. It only declares functions inside an include guard.

## Dependencies
The includer must provide `struct amdgpu_device`.

## Integration points
GMC v12.0 or related initialization code can include this header to opt into v12.1 GMC callbacks, IRQ callbacks, and VRAM metadata setup.

## Risks
Because this header exports setters rather than a full IP block, callers must invoke the right combination and order. Type visibility depends on include order.

## Test/build signals
Compile/link coverage confirms the three helper functions exist. Runtime coverage appears when v12.1-capable hardware uses these helpers during GMC initialization.
