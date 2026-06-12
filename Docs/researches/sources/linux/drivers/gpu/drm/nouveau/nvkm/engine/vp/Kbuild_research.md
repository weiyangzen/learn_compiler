# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/vp/Kbuild

## Purpose
- Build manifest for the VP engine, selecting the G84 Xtensa-backed video processor object.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `nvkm-y += nvkm/engine/vp/g84.o`.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 1 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `nvkm-y += nvkm/engine/vp/g84.o`.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- The VP implementation is a thin consumer of the generic Xtensa engine helper.
- FIFO class binding and interrupt handling are shared with other Xtensa-backed video engines.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
