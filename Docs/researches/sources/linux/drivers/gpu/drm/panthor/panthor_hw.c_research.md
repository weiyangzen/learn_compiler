# Research: sources/linux/drivers/gpu/drm/panthor/panthor_hw.c

## Purpose
Provides Panthor hardware discovery and architecture binding. It reads GPU identity/features, selects architecture-specific operation tables, names known Mali GPU products, handles optional shader-present overrides, and registers power-status tracing hooks.

## Important APIs and Data Structures
Private `struct panthor_hw_entry` maps architecture-major ranges to `struct panthor_hw` instances. v10-v13 ops use GPU register helpers for soft reset and L2 power; v14 ops use the power-controller module. Public functions are `panthor_hw_init()`, `panthor_hw_power_status_register()`, and `panthor_hw_power_status_unregister()`.

## Control Flow
Init reads `GPU_ID`, rejects zero, binds an operation table based on `GPU_ARCH_MAJOR`, reads GPU/CSF/core/L2/tiler/mem/MMU/thread/coherency/texture/address-space/features registers, chooses present-bit registers from either legacy GPU or v14 power-controller space, applies optional `shader-present` nvmem override, logs model/features/present masks, and leaves `ptdev->hw` ready for device code. Power tracing registration locates the `panthor` platform driver and iterates bound devices to enable or disable power-change IRQ ops.

## Dependencies
Depends on Panthor device, GPU, power-controller, and register headers, platform bus driver lookup, nvmem consumer API, DRM logging, and product/feature extraction macros from `panthor_regs.h`.

## Integration Points
Called early by `panthor_device_init()` before power/GPU/MMU/FW setup that requires `ptdev->gpu_info` and `ptdev->hw`. Trace registration hooks are likely used by tracepoint enable/disable code. Firmware path selection uses `gpu_info.gpu_id` populated here.

## Risks
Unsupported architecture majors return `-EOPNOTSUPP`. Product-name inference depends on architecture/product major, shader count, and ray-intersection bit; unknown IDs still continue with a generic name if architecture ops exist. The nvmem shader-present override can mask hardware registers and must be correct for the SoC. v14 changes present and power-control register sources, so `panthor_hw_has_pwr_ctrl()` must match actual hardware.

## Test and Build Signals
Build requires nvmem and Panthor power/GPU symbols. Runtime signals include probe logs naming the GPU, feature/present masks, successful firmware path derived from architecture, and trace power IRQ enable/disable without warnings.
