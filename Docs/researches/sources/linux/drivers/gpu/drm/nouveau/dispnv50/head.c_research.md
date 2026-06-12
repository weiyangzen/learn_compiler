# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/head.c

## Purpose
`head.c` implements the generic DRM CRTC layer for NV50 display heads. It translates DRM CRTC atomic state into `nv50_head_atom` state, manages LUT/color/scaler/dither/procamp decisions, invokes generation-specific `nv50_head_func` callbacks, and creates CRTC objects with base, overlay, and cursor planes.

## Important APIs/data structures
Public APIs are `nv50_head_flush_set()`, `nv50_head_flush_set_wndw()`, `nv50_head_flush_clr()`, and `nv50_head_create()`. The main data structure is `struct nv50_head`, which contains the function table, display pointer, `nouveau_crtc`, CRC state, output LUT, and optional MST encoder. The `nv50_head_func` callback table comes from `head.h`.

## Control flow
Atomic check validates LUT sizes, computes mode timing fields, derives viewport scaling and underscan, sets dither/procamp values from connector state, and computes set/clear masks by comparing old and new state. Flush clear disables CRC, output LUT, core, and cursor state. Flush set programs view, mode, core, base/overlay bounds, dither, procamp, CRC, and output-resource state; a second `flush_set_wndw()` phase handles cursor and output LUT after window assignment. Creation selects legacy base/overlay planes before GV100 and unified windows on GV100+, initializes color management, allocates output LUT memory when supported, and registers vblank events.

## Dependencies
The file depends on the listed head, base, core, cursor, overlay, CRC, LUT, and atom contracts, plus DRM atomic helper, EDID, and vblank APIs. Generation-specific callbacks are supplied by the head files in this work item.

## Integration points
`disp.c` calls `nv50_head_create()` during display creation and invokes flush helpers during atomic commit. `wndw.c` feeds per-plane ownership and LUT information into `nv50_head_atom`. CRC hooks integrate with head late registration and vblank handling.

## Risks
Set/clear mask errors can leave hardware state stale or disable active scanout. LUT ownership is subtle when indexed formats borrow the core output LUT as an input LUT. The initial window assignment workaround splits head programming across two phases; moving cursor/LUT updates earlier can trigger hardware state checks.

## Test/build signals
Build coverage validates callback signatures. Runtime signals include correct modeset timing, scaling, dithering, procamp properties, gamma/degamma acceptance, vblank delivery, CRC source registration on supported generations, and absence of core notifier timeouts during head changes.
