# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/headc37d.c

## Purpose
`headc37d.c` implements GV100/Turing-style head methods using NVC37D push commands. It covers output resource setup, procamp, dither, cursor control, output LUT programming, raster mode, viewport sizing, and static window-to-head mapping.

## Important APIs/data structures
Exported helpers are `headc37d_view()`, `headc37d_curs_format()`, `headc37d_curs_set()`, `headc37d_curs_clr()`, `headc37d_dither()`, and `headc37d_static_wndw_map()`. `const struct nv50_head_func headc37d` binds these plus private mode, OLUT, procamp, and OR callbacks.

## Control flow
The mode path writes raster size/sync/blank registers, uses raw `PUSH_NVSQ` writes for secondary vertical blank and interlace fields, sets pixel clock frequency, and writes head usage bounds. The cursor path programs control, composition, context DMA, and offset. The output LUT path sets control, offset, and DMA context; validation allows 256 or 1024 entries and uses the NV907D LUT loader.

## Dependencies
It depends on `head.h`, `atom.h`, `core.h`, `pushc37b`, and `clc37d` register definitions. It reuses `head907d_ilut_check()` and `head907d_olut_load()` from the generation bridge.

## Integration points
`head.c` calls `static_wndw_map()` during atomic check when the core requires fixed window ownership. `disp.c` relies on that mapping before first window assignment on GV100+ style hardware.

## Risks
The file contains documented hacks for depth translation, raw register sequences, and head usage bounds placement. Static window mapping assumes two windows per head, which constrains flexible ownership support.

## Test/build signals
Build confirms C37D class definitions. Runtime signals include successful GV100+ modesets, cursor blending, 1024-entry output LUT operation, window ownership setup, and output depth programming without invalid state.
