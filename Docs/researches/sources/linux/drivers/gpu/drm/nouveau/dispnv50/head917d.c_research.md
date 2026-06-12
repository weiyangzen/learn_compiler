# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/head917d.c

## Purpose
`head917d.c` customizes the Kepler/GK104 head behavior for NV917D-specific base bounds, cursor control, cursor size support, and dither programming while reusing the NV907D head model.

## Important APIs/data structures
It exports `head917d_curs_layout()` and publishes `const struct nv50_head_func head917d`. Private callbacks cover `head917d_dither()`, `head917d_base()`, and `head917d_curs_set()`.

## Control flow
The base callback sets pixel-depth usage bounds and marks the 1025-entry base LUT usage when a base plane is present. Cursor layout is chosen from the framebuffer width and supports 32, 64, 128, and 256 pixels. Other operations dispatch to NV907D or NV507D helpers through the callback table.

## Dependencies
It depends on `head.h`, `core.h`, NVIF push helpers, and `cl917d` register definitions. It consumes `nv50_wndw_atom` state for cursor layout and `nv50_head_atom` for dither/base/cursor programming.

## Integration points
`head.c` uses this table for matching display classes. Later head tables reuse `head917d_curs_layout()` to support larger cursor sizes on newer hardware.

## Risks
Cursor layout uses framebuffer width rather than the image width field used by older code, so mismatched cursor state can be rejected. Base LUT usage bounds must align with output LUT state or hardware validation can fail.

## Test/build signals
Build validates NV917D methods. Runtime signals include 128/256 cursor acceptance on capable hardware, base-plane activation with LUT usage bounds, and inherited NV907D mode/LUT/OR behavior.
