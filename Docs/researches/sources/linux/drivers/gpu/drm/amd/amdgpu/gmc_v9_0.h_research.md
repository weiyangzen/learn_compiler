# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.h

## Purpose
This header exposes the SOC15/GFX9 GMC implementation to AMDGPU block assembly code. It also declares a resume helper for restoring saved generation-specific registers.

## Important APIs/Data Structures
The file declares `gmc_v9_0_ip_funcs`, `gmc_v9_0_ip_block`, and `gmc_v9_0_restore_registers(struct amdgpu_device *adev)`. The IP funcs table is exported in addition to the block descriptor, which allows other generation code to reuse or inspect the v9 lifecycle table if needed.

## Control Flow
There is no local control flow beyond the include guard. Runtime flow begins when the device binds `gmc_v9_0_ip_block`; `gmc_v9_0_restore_registers` is called by resume paths that need to restore saved DCE/HDP-facing register state.

## Dependencies
The header depends on AMDGPU core declarations for `struct amd_ip_funcs`, `struct amdgpu_ip_block_version`, and `struct amdgpu_device`. It follows the local style of relying on surrounding AMDGPU headers for those definitions.

## Integration Points
This header is consumed by SOC15 ASIC setup and by code that needs the v9 register restore helper. The implementation integrates much more broadly than earlier GMC generations: VM hubs, GFXHUB, MMHUB, ATHUB, UMC, RAS, XGMI, HDP, memory partitioning, and VM fault IRQ paths all hang off the exported block.

## Risks
Because this header exposes both the block and the function table, changes to the implementation symbols have wider link-time blast radius. The restore helper must stay synchronized with whatever state `gmc_v9_0.c` saves during software initialization and suspend preparation.

## Test/Build Signals
Compilation and link checks should resolve the block, funcs table, and restore helper. Runtime signals include correct v9 block registration, successful VM hub initialization, and resume tests verifying the saved register is restored without warnings.
