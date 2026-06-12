# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/oimm.h

## Purpose
`oimm.h` declares overlay immediate-channel initialization interfaces.

## Important APIs/data structures
The header declares `oimm507b_init` and the selector `nv50_oimm_init`. It includes `wndw.h` so callers and implementations share `struct nv50_wndw`.

## Control flow
There is no direct control flow. The declarations support overlay construction paths.

## Dependencies
It depends on `wndw.h`, which brings in display/window atom types and DMA channel declarations.

## Integration points
`ovly.c` includes this header to attach an immediate channel to overlay windows, and `oimm507b.c` provides the implementation.

## Risks
Because only one concrete initializer is declared, future overlay immediate classes need this contract extended if their behavior diverges.

## Test/build signals
Build signals are successful prototypes for `ovly.c` and `oimm507b.c`. Runtime signals are overlay point updates through `wndw->immd`.
