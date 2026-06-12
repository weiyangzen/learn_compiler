# Research: sources/linux/include/video/mmp_disp.h

## Purpose
`mmp_disp.h` defines the Marvell MMP display controller framework interfaces for paths, overlays, panels, display modes, pixel formats, and platform data.

## Important APIs/Data Structures
Pixel format constants cover packed/planar YUV, RGB565/1555/888, RGBA/BGRA, RGB666 output, and pseudocolor. `pixfmt_to_stride()` maps formats to bytes per pixel or luma stride. `struct mmp_win` describes source/destination sizes, position, crop, pixel format, and per-plane pitch. `struct mmp_addr` stores up to six physical addresses. `struct mmp_mode` describes timing, polarity, pixel clock, refresh, resolution, and output format. `struct mmp_overlay_ops`, `struct mmp_overlay`, `struct mmp_panel`, `struct mmp_path_ops`, and `struct mmp_path` form the runtime object model. Registration and lookup functions include `mmp_get_path()`, `mmp_register_path()`, `mmp_unregister_path()`, `mmp_register_panel()`, and `mmp_unregister_panel()`. Machine-info structs describe buffer, controller path, platform, and panel configuration.

## Control Flow
Controller drivers register paths with `mmp_register_path()` using `struct mmp_path_info`. Panels register separately and connect by path name. Buffer or fb code looks up a path, obtains an overlay, sets fetch ID/window/address, then turns overlays and paths on or off through inline wrappers. Mode changes call `mmp_path_set_mode()`, while modelist queries flow through path or panel callbacks.

## Dependencies
The header includes `<linux/kthread.h>` and relies on kernel device, list, mutex, and fixed-width integer types from include context. The flexible array `overlays[] __counted_by(overlay_num)` depends on compiler/kernel support for `__counted_by`.

## Integration Points
It integrates MMP controller drivers, panel drivers, and buffer/fb clients. `mmp_mach_plat_info` and related machine structs are platform-data integration points. The overlay operation table is the key bridge from generic display code to controller-specific register programming.

## Risks
Inline wrappers check for null object pointers but do not verify callback pointers, so partially initialized paths or overlays can crash. `pixfmt_to_stride()` returns `1` for planar YUV and pseudocolor, which is a per-plane stride unit rather than total bytes per full pixel; callers must handle chroma planes separately. Registration by string path names can fail silently if names do not match.

## Test/Build Signals
Build signals are successful compilation of MMP path, overlay, panel, and buffer drivers. Runtime signals include path registration/lookup, panel attachment, modelist propagation, mode set, overlay window/address programming, and expected on/off state names from `stat_name()`.
