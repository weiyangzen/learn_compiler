# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sw/Kbuild

## Purpose
- Build manifest for the software engine implementation, including common engine/channel/NVSW code and NV04/NV10/NV50/GF100 variants.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `nvkm-y += nvkm/engine/sw/base.o`, `nvkm-y += nvkm/engine/sw/nv04.o`, `nvkm-y += nvkm/engine/sw/nv10.o`, `nvkm-y += nvkm/engine/sw/nv50.o`, `nvkm-y += nvkm/engine/sw/gf100.o`, `nvkm-y += nvkm/engine/sw/chan.o`, `nvkm-y += nvkm/engine/sw/nvsw.o`.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 7 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `nvkm-y += nvkm/engine/sw/base.o`, `nvkm-y += nvkm/engine/sw/nv04.o`, `nvkm-y += nvkm/engine/sw/nv10.o`, `nvkm-y += nvkm/engine/sw/nv50.o`, `nvkm-y += nvkm/engine/sw/gf100.o`, `nvkm-y += nvkm/engine/sw/chan.o`, `nvkm-y += nvkm/engine/sw/nvsw.o`.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- Used by FIFO channel object creation so user-visible NVIF software classes can receive methods and events.
- Variant files provide per-chip `nvkm_sw_func` tables consumed by the common SW base constructor.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
