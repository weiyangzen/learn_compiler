# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fault/gp10b.c

## Purpose
This file adapts GP100-style fault-buffer handling to GP10B by changing memory pinning to use a direct memory address rather than BAR2.

## Important APIs/Data Structures
Exports are `gp10b_fault_buffer_pin` and `gp10b_fault_new`. The static `nvkm_fault_func` reuses GP100 interrupt, info, init, fini, and interrupt-enable callbacks while using GP10B pinning.

## Control Flow
Construction calls `nvkm_fault_new_`. During generic buffer oneinit, pinning returns `nvkm_memory_addr(buffer->mem)`. All other buffer setup follows GP100 logic.

## Dependencies
Depends on core memory helpers, GP100 fault helper declarations from `priv.h`, and NVIF Maxwell fault buffer class IDs.

## Integration Points
Used for Tegra GP10B fault handling where system memory addressability differs from discrete GPUs. Generic fault base handles lifecycle and user object exposure.

## Risks
Using direct memory address is platform-specific; wrong memory target or address visibility would make the hardware fault buffer unusable. Reusing GP100 registers assumes GP10B register compatibility.

## Test/Build Signals
Build requires GP100 helper symbols. Runtime validation should confirm programmed fault buffer address is reachable by hardware and events arrive through the GP100-compatible interrupt path.
