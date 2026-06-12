# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/lut.c

## Purpose
`lut.c` manages double-buffered VRAM allocations for NV50 display color lookup tables and loads DRM color LUT blobs into hardware-specific memory layouts.

## Important APIs/data structures
The file implements `nv50_lut_init`, `nv50_lut_fini`, and `nv50_lut_load` for `struct nv50_lut`. It consumes a hardware-specific load callback supplied by head/window function tables.

## Control flow
Initialization allocates two mapped VRAM buffers sized for 257 entries before GF110 and 1025 entries on GF110+. Loading chooses the requested buffer, maps the DRM blob data if present, otherwise builds a temporary 1024-entry identity ramp, calls the supplied loader, and returns the VRAM address. Finalization destroys both NVIF memory objects.

## Dependencies
It depends on DRM color-management helpers, DRM property blobs, `disp.h`, `lut.h`, NVIF memory/class APIs, and load callbacks from head/window generation files.

## Integration points
`head.c` uses `nv50_lut_load` for output LUT updates. `wndw.c` uses it for window input LUTs. Head/window constructors allocate `struct nv50_lut` only when the selected function table supports LUT programming.

## Risks
Identity generation assumes the hardware loader can accept 1024 entries; pre-GF110 allocation is smaller, but identity loading is used only through callbacks selected by hardware support. Buffer toggling is controlled by callers, so stale buffer selection can cause visible color glitches.

## Test/build signals
Signals include successful VRAM allocation/map, accepted gamma/degamma commits, no null-memory warnings when identity LUTs are generated, and correct color output across LUT buffer flips.
