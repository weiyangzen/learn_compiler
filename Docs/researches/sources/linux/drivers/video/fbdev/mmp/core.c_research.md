# Research: sources/linux/drivers/video/fbdev/mmp/core.c

## Purpose

`mmp/core.c` implements the shared registry for Marvell MMP display paths, overlays, and panels. It lets hardware controller drivers publish paths, panel drivers attach by path name, and framebuffer drivers look up paths and overlays.

## Important APIs/Data Structures

Exported APIs are `mmp_register_panel()`, `mmp_unregister_panel()`, `mmp_get_path()`, `mmp_register_path()`, and `mmp_unregister_path()`. The file manages global `panel_list` and `path_list` under `disp_lock`. Default path ops include overlay lookup, overlay-status aggregation, and modelist forwarding to the attached panel.

## Control Flow

Panel registration adds the panel to `panel_list` and immediately connects it to an already registered path with a matching `plat_path_name`. Path registration allocates a flex-array `struct mmp_path`, searches for an existing panel by name, installs default ops where absent, initializes each overlay and its mutex, and appends the path to `path_list`. Unregistration removes the list entry, disconnects panels or overlays, destroys mutexes, and frees memory.

## Dependencies

The file depends on `video/mmp_disp.h` for public path/panel/overlay structures, Linux list and mutex primitives, slab allocation helpers, exports, and module metadata.

## Integration Points

`mmp_ctrl.c` registers hardware paths, `tpo_tj032md01bw.c` registers panels, and `mmpfb.c` obtains the path/overlay used for framebuffer scanout. Matching is string-based through `path->name` and `panel->plat_path_name`.

## Risks

The global registry stores raw pointers and does not take module/device references. Path and panel lifetime must therefore be coordinated by probe/remove ordering. `BUG_ON()` in `path_get_modelist()` is harsh for invalid callers. Name mismatch leaves a panel or framebuffer without a path.

## Test/Build Signals

Build signals include exported GPL symbols resolving across MMP modules. Runtime signals include logs showing panel/path connection, successful `mmp_get_path()` from the fb driver, valid overlay lookup, and proper cleanup without dangling list entries.
