# Research: sources/linux/include/video/omapvrfb.h

## Purpose
`omapvrfb.h` declares the OMAP VRFB rotation-engine interface and context state. It lets display code allocate VRFB contexts, size backing memory, set up rotated views, map rotation angles, and restore context after power events.

## Important APIs/Data Structures
`OMAP_VRFB_LINE_LEN` is the fixed line length. `struct vrfb` stores context ID, four virtual/physical view addresses, resolution, offsets, bytes per pixel, and YUV mode. With `CONFIG_OMAP2_VRFB`, functions include support query, context request/release, size adjustment, minimum physical size, max height calculation, setup, angle mapping, and context restore. Without that config, inline stubs return false, zero, or no-op.

## Control Flow
Consumers check `omap_vrfb_supported()`, request a context, adjust dimensions and allocate enough physical memory, call `omap_vrfb_setup()` with the base physical address and format properties, map the desired rotation angle through `omap_vrfb_map_angle()`, and release the context when done. Resume paths can call `omap_vrfb_restore_context()`.

## Dependencies
The header needs kernel types such as `u8`, `u16`, `u32`, `bool`, and `void __iomem *` from the include context. It is controlled by `CONFIG_OMAP2_VRFB`.

## Integration Points
It integrates OMAP framebuffer/display rotation with memory allocation and MMIO mapping. It is also referenced by display code that supports rotation types such as VRFB in OMAP DSS.

## Risks
The disabled stubs can make calls appear successful while no rotation hardware exists, especially `omap_vrfb_request_ctx()` and `omap_vrfb_map_angle()` returning zero. The four address views must be interpreted consistently by rotation angle. Size calculations must account for bytes per pixel and YUV mode or memory can be underallocated.

## Test/Build Signals
Build signals include both `CONFIG_OMAP2_VRFB` enabled and disabled builds. Runtime signals include successful context allocation, correctly rotated framebuffer views, valid physical-size calculations, and restored mappings after suspend/resume.
