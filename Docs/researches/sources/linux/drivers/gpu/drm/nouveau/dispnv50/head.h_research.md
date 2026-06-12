# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/head.h

## Purpose
`head.h` declares the NV50 head abstraction and the generation-specific callback surface used to program display heads from atomic state.

## Important APIs/data structures
`struct nv50_head` combines the callback table, display pointer, DRM/Nouveau CRTC base, CRC state, output LUT memory, and MST encoder. `struct nv50_head_func` provides callbacks for view, mode, output LUT, input LUT validation, core scanout, cursor layout/format/control, base/overlay bounds, dither, procamp, output resource, static window mapping, and display ID programming. The header declares all generation tables from `head507d` through `headca7d`.

## Control flow
The header has no runtime flow, but it defines the dispatch that `head.c` uses during atomic check and commit. Generation-specific source files fill in compatible subsets and reuse older callbacks where register programming is unchanged.

## Dependencies
It includes display, atom, CRC, LUT, CRTC, and encoder declarations. It also forward-depends on `struct nv50_wndw_atom` through callback signatures supplied by the atom/window state layer.

## Integration points
`disp.c` reaches head creation through this header, while window and cursor code rely on cursor layout/format callbacks when preparing head state. Output-path code uses `display_id()` for MST/SST display ID updates on newer hardware.

## Risks
The callback table is broad and partially optional. Missing callbacks must match the assumptions in `head.c`; for example, `or` may be NULL on older hardware, while LUT callbacks gate color management allocation. Prototype drift breaks multiple generation files.

## Test/build signals
Compile errors are strong signals for function-table mismatches. Runtime signals include successful head creation for each display class and correct behavior when callbacks are intentionally NULL or inherited from older generations.
