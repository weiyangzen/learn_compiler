# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/head507d.c

## Purpose
`head507d.c` is the baseline NV50 head method encoder. It programs procamp, dither, base/overlay usage bounds, cursor control, core scanout, output LUT, mode timing, and viewport scaling using NV507D core-channel methods.

## Important APIs/data structures
It exports reusable functions such as `head507d_view()`, `head507d_mode()`, `head507d_olut()`, `head507d_core_calc()`, `head507d_core_clr()`, cursor layout/format helpers, `head507d_base()`, `head507d_ovly()`, `head507d_dither()`, and `head507d_procamp()`. `const struct nv50_head_func head507d` binds these into the callback table.

## Control flow
Each setter waits for core push-buffer space, emits one or more NV507D methods, and returns a push wait error if space is unavailable. `head507d_core_calc()` derives a dummy pitch scanout surface when base is absent but overlay/cursor requires a visible core. `head507d_olut()` accepts only 256-entry gamma LUTs and selects lores or hires mode based on base bytes-per-pixel.

## Dependencies
It depends on `head.h`, `core.h`, NVIF push macros, and `cl507d` register definitions. It uses `nv50_disp(...)->core->chan.push` to send methods.

## Integration points
`head.c` invokes these callbacks directly for NV50 and indirectly through later generation tables that reuse unchanged operations. Overlay/base plane atomic checks set `asyh->base.cpp` and `asyh->ovly.cpp`, which these usage-bound methods consume.

## Risks
Cursor/core ordering is sensitive: `head507d_core_set()` forces cursor and LUT reprogramming to avoid invalid hardware state when context DMA changes. The dummy core surface path can underrepresent actual scanout needs if overlay-only or cursor-only state changes are mishandled.

## Test/build signals
Build signals include NV507D method and field availability. Runtime signals include successful 256-entry gamma programming, cursor display at supported 32/64 sizes, base/overlay enable and disable, scaler programming, and no EVO invalid-state reports on core updates.
