# Research: sources/linux/drivers/gpu/drm/panthor/panthor_gpu.h

## Purpose
Declares the GPU block management interface and convenience macros for power operations across Panthor modules.

## Important APIs and Data Structures
Exposes lifecycle functions, block power on/off functions, macros `panthor_gpu_power_on()` and `panthor_gpu_power_off()` that compose register names from block type, L2 power helpers, cache flush, soft reset, and power-changed IRQ toggles.

## Control Flow
There is no executable flow in the header. Callers use the generic block functions directly or the register-composing macros to power GPU blocks, flush caches, reset, and handle PM transitions.

## Dependencies
Depends on Linux integer types and `struct panthor_device`. The macros require register symbols like `L2_PWRON`, `L2_PWRTRANS`, and `L2_READY` from included register headers in the calling translation unit.

## Integration Points
Included by device, firmware, hardware abstraction, and potentially MMU/scheduler code. `panthor_hw.c` binds architecture-specific ops to functions declared here for pre-v14 GPUs.

## Risks
Power macros perform token concatenation, so the `type` argument must match a register prefix exactly. Callers must ensure runtime PM and IRQ state are valid before invoking functions that touch hardware.

## Test and Build Signals
Build validates function definitions and macro register names. Runtime validation is indirect through GPU init, L2 power, cache flush, reset, and PM paths.
