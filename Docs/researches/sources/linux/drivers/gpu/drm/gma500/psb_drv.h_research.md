# Research: sources/linux/drivers/gpu/drm/gma500/psb_drv.h

## Purpose
Defines the central GMA500 private driver contract: device IDs, MMIO offsets, register access macros, MMU flags, IRQ bits, shared state structures, chip operation callbacks, and cross-file function declarations.

## Important APIs/Data Structures
Major structures include `drm_psb_private`, `psb_ops`, `psb_offset`, `psb_pipe`, `psb_state`, `cdv_state`, `psb_save_area`, `intel_gmbus`, `sdvo_device_mapping`, and `psb_intel_opregion`. Important macros include `IS_PSB`, `IS_MRST`, `IS_CDV`, `REG_READ/WRITE`, `PSB_RVDC32/WVDC32`, and `PSB_RSGX32/WSGX32`.

## Control Flow
No standalone control flow exists, but the header defines how the whole driver dispatches behavior: `drm_psb_private->ops` points to a `psb_ops` table whose callbacks are used by driver load, modeset, power, backlight, and suspend/resume paths.

## Dependencies
Includes GTT, Intel BIOS, MMU, Oaktrail, OpRegion, power, Intel display, and PSB register headers plus DRM device types.

## Integration Points
Included by most GMA500 source files. It is the bridge among PCI probe state, memory managers, display outputs, power management, interrupt handling, BIOS data, and chip-specific implementations.

## Risks
Large shared headers can create tight coupling and hidden include-order dependencies. Register access macros assume local variables named `dev` or `dev_priv`, which is convenient but fragile during refactoring.

## Test/Build Signals
Compile success across the driver is the main signal. Runtime validation comes from all users of the shared state and register macros during probe, modeset, suspend, and teardown.
