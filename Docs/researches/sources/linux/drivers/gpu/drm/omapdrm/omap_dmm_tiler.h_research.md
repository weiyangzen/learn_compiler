# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_dmm_tiler.h

## Purpose
This public DMM/TILER header defines TILER formats, allocation block types, orientation/address constants, and the API used by GEM/framebuffer/fbdev code to reserve, program, address, and inspect TILER memory.

## Important APIs/Data Structures
Key types are `enum tiler_fmt`, `struct pat_area`, and `struct tiler_block`. Important constants define slot/container dimensions, TILER page size, view base addresses, orientation masks (`MASK_XY_FLIP`, `MASK_X_INVERT`, `MASK_Y_INVERT`), access mode fields, and `TIL_ADDR()`. Public functions include reservation/release, pin/unpin, address helpers, stride/size/alignment helpers, CPU cache flag query, DMM availability, optional `tiler_map_show()`, and `extern struct platform_driver omap_dmm_driver`. Inline helpers `gem2fmt()` and `validfmt()` map GEM flags to TILER formats and validate formats.

## Control Flow
There is no executable flow beyond inline mapping/validation. Callers reserve a block, pin pages into it, get a system-space or transformed-space DMA address for scanout, and later unpin/release the block.

## Dependencies
The header includes `omap_drv.h` for GEM flag definitions and `tcm.h` for TCM area/list structures. It is implemented by `omap_dmm_tiler.c`.

## Integration Points
Framebuffer scanout uses orientation masks and stride/address helpers for tiled rotation. GEM memory management uses `gem2fmt()`, reservations, pin/unpin, and cache flags. Debugfs uses `tiler_map_show()` when configured.

## Risks
Orientation constants encode hardware address bits and must match both DSS rotation semantics and DMM TILER hardware. `TIL_ADDR()` truncates to `u32`, so callers assume 32-bit TILER address space. Inline format mapping depends on `OMAP_BO_TILED_MASK` values from the DRM UAPI.

## Test/Build Signals
Build signals include successful compilation of TILER callers. Runtime signals include correct tiled buffer allocation, rotated scanout, NV12/packed format stride handling, and DMM debug map output.
