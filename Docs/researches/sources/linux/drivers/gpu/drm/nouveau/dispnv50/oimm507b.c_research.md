# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/oimm507b.c

## Purpose
`oimm507b.c` constructs the legacy overlay immediate channel object and attaches cursor-style immediate update functions to overlay windows.

## Important APIs/data structures
The exported API is `oimm507b_init`. Internal `oimm507b_init_` creates an NVIF display channel with `struct nvif_disp_chan_v0 { .id = wndw->id }` and assigns `wndw->immd = &curs507a`.

## Control flow
Initialization constructs an NVIF object under the display object, maps it, and records the immediate function table. Failures are logged with the class ID and returned to the caller.

## Dependencies
It depends on `oimm.h`, `nvif/if0014.h`, the display object reachable through `nv50_disp`, and the `curs507a` immediate function table declared in `wndw.h`.

## Integration points
`nv50_oimm_init` calls this for supported overlay immediate classes. Common window flush code later uses `wndw->immd->point` and `update` when `asyw->set.point` is true.

## Risks
Unlike `wimmc37b`, this path uses a directly constructed object and does not wrap it in `nv50_dmac_create`; push setup details depend on the mapped object semantics and `curs507a` compatibility.

## Test/build signals
Signals include successful `kmsOvim` allocation/mapping and correct overlay position updates without full overlay-channel reprogramming.
