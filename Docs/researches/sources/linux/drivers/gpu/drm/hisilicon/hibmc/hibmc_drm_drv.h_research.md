# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.h

## Purpose
- Defines the shared hibmc DRM private data structures and cross-file function declarations.
- Provides the common object layout used by the display engine, VDAC, DP, I2C, debugfs, and PCI driver files.

## Important APIs/Data Structures
- `struct hibmc_vdac` embeds a DRM encoder, connector, I2C adapter, and bit-bang algorithm data for the VGA/DDC path.
- `struct hibmc_drm_private` embeds MMIO state, the DRM device, primary plane, CRTC, VDAC output, and DP output.
- Conversion helpers `to_hibmc_vdac()`, `to_hibmc_dp()`, and `to_hibmc_drm_private()` recover containing objects from DRM pointers.
- Declares power/gate helpers, display-engine/VDAC/DP initialization, DDC create/delete, debugfs init, and DP HPD ISR.

## Control Flow
- This header has no executable flow; it defines the shared state graph that probe initializes and KMS/interrupt/debugfs paths operate on.

## Dependencies
- Depends on GPIO/I2C bit-bang types, DRM framebuffer types, and the DP hardware header.
- The embedded DP and VDAC structures make connector/encoder lifetimes part of the hibmc private object lifetime.

## Integration Points
- Included by every requested hibmc non-DP implementation file.
- Defines the private structure allocated by `devm_drm_dev_alloc()` in the PCI driver.

## Risks
- Structural changes to `hibmc_drm_private` affect allocation, conversion helpers, and all KMS object users.
- Because connector/encoder objects are embedded, cleanup must use DRM-managed or explicit cleanup paths rather than freeing subobjects independently.
- Function declarations in this header are the main cross-file contract; stale prototypes become build failures across the hibmc driver.

## Test/Build Signals
- Compile success across all hibmc translation units is the primary signal.
- Runtime object conversion is exercised by connector detection, encoder callbacks, CRTC paths, debugfs operations, and IRQ handlers.
