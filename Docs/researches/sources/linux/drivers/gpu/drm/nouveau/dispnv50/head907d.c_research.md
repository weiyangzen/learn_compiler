# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/head907d.c

## Purpose
`head907d.c` implements the GF110-era head callback table with output-resource control, larger output LUT support, updated cursor/context methods, base/overlay bounds, mode timing, viewport limits, dither, and procamp.

## Important APIs/data structures
Exported helpers include `head907d_view()`, `head907d_mode()`, `head907d_olut()`, `head907d_ilut_check()`, `head907d_olut_set()`, `head907d_olut_clr()`, `head907d_core_set()`, `head907d_core_clr()`, `head907d_curs_set()`, `head907d_curs_clr()`, `head907d_ovly()`, `head907d_procamp()`, `head907d_or()`, and `head907d_olut_load()`. `head907d` binds them with reused NV507D cursor layout/format and core calculation.

## Control flow
Atomic commit callbacks emit NV907D methods through the core push buffer. `head907d_or()` programs sync polarity, CRC mode, pixel depth, and head structure. LUT validation accepts 256 or 1024 entries, chooses the matching interpolation mode, writes 14-bit values with an offset bias, and appends a replicated final entry.

## Dependencies
It depends on DRM connector/mode/vblank headers, Nouveau BIOS/connector headers, `head.h`, `core.h`, `crc.h`, NVIF push helpers, and `cl907d` register definitions.

## Integration points
Later files reuse `head907d` functions heavily, especially LUT loading, 1024-entry LUT validation, core methods, cursor clear, overlay bounds, procamp, and OR programming. `disp.h` declares `head907d_olut_load()` for shared LUT loaders.

## Risks
Pixel-depth mapping and OR programming directly affect output enable. LUT sizes must match `drm_crtc_enable_color_mgmt()` and allocated VRAM size. The output LUT clear must also clear context DMA or later scans can reference stale memory.

## Test/build signals
Build validates NV907D definitions. Runtime signals include 256/1024 gamma acceptance, 256/1024 degamma validation through `head907d_ilut_check()`, output-resource CRC/depth changes, and correct cursor/core reprogramming on modesets.
