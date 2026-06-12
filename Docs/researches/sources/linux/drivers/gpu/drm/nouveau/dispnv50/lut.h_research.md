# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/lut.h

## Purpose
`lut.h` declares the small shared LUT allocation wrapper used by head and window color-management code.

## Important APIs/data structures
`struct nv50_lut` contains two `nvif_mem` buffers for double-buffered LUT updates. The header declares `nv50_lut_init`, `nv50_lut_fini`, and `nv50_lut_load`.

## Control flow
There is no local control flow. Callers initialize the object during head/window creation, alternate buffers during atomic check, load data during commit, and destroy the buffers on object teardown.

## Dependencies
It includes `nvif/mem.h` and forward-declares DRM color blob/LUT and `struct nv50_disp`.

## Integration points
`head.h` embeds an output LUT in `struct nv50_head`; `wndw.h` embeds an input LUT in `struct nv50_wndw`. Generation files supply the format-specific loader passed to `nv50_lut_load`.

## Risks
The abstraction deliberately does not encode LUT size or format; callers must validate sizes through generation-specific callbacks before loading.

## Test/build signals
Build signals are successful includes from head/window code. Runtime signals are successful color-management commits and clean teardown without leaked NVIF memory.
