# Research: sources/linux/drivers/gpu/drm/gma500/mid_bios.h

## Purpose
Declares the MID BIOS/GCT setup hook used by Oaktrail-family chip initialization.

## Important APIs/Data Structures
The file forward-declares `struct drm_device` and exposes `mid_chip_setup(struct drm_device *dev)`.

## Control Flow
There is no executable control flow in the header. It gives callers a stable prototype for the implementation in `mid_bios.c`.

## Dependencies
Only depends on the DRM device type name. The implementation depends on PCI, MMIO mapping, and GCT structures, but this header intentionally hides those details.

## Integration Points
Included by `mid_bios.c`, `oaktrail_device.c`, and `psb_drv.c`. `oaktrail_chip_setup()` calls the declared function before deciding whether to fall back to OpRegion/Intel BIOS parsing.

## Risks
No include guard is present. In practice the file is small and only contains a forward declaration/prototype, but repeated inclusion could still be cleaned up.

## Test/Build Signals
Compile success confirms the prototype matches the implementation and call sites. There are no direct runtime signals from the header.
