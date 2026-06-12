# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/disp.h

## Purpose
`disp.h` defines the shared NV50 display KMS contract used by display creation, heads, planes, output paths, and DMA channels. It centralizes the display-private object, shared sync-buffer offsets, interlock categories, channel structures, and public helpers for DMAC and output resolution.

## Important APIs/data structures
`struct nv50_disp` stores the NVIF display object, core channel, caps object, shared `sync` BO, and core mutex. `struct nv50_disp_interlock` names interlock domains: core, cursor, base, overlay, window, and immediate window. `struct nv50_chan` and `struct nv50_dmac` model EVO/NVD channels and their push buffers. `struct nv50_outp_atom` tracks output-path enable/disable work during atomic commits. Public declarations include `nv50_dmac_create()`, `nv50_dmac_destroy()`, `nv50_real_outp()`, `corec37d_ntfy_init()`, and `head907d_olut_load()`.

## Control flow
The header itself has no runtime flow, but its offsets and structures drive `disp.c` commit sequencing and `wndw.c` notifier/semaphore programming. The `nv50_disp(dev)` inline retrieves the display-private object from `nouveau_display(dev)->priv`.

## Dependencies
It includes Linux workqueue support, NVIF memory and push interfaces, and Nouveau display definitions. It forward-declares MST and encoder structures to avoid pulling full definitions into all display files.

## Integration points
Every listed display component includes or depends on this header directly or through head/window headers. The sync offset macros define the ABI between core, base, overlay, and window channels that share the notifier BO.

## Risks
Changing sync offsets or interlock enum ordering can break commit synchronization across channels. `nv50_dmac` fields mirror push-buffer hardware state, so incompatible semantic changes would affect all generation-specific methods. `nv50_real_outp()`'s MST behavior is documented here and must remain consistent with `disp.c`.

## Test/build signals
Compile success across all listed files is the main header signal. Runtime validation is indirect: atomic commits should not timeout on core/window notifiers, and MST encoders should resolve to a real output only when attached.
