# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sec2/Kbuild

## Purpose
- Build manifest for the SEC2 engine implementation objects across common, GP102/GP108, TU102, GA102, and R535 paths.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `nvkm-y += nvkm/engine/sec2/base.o`, `nvkm-y += nvkm/engine/sec2/gp102.o`, `nvkm-y += nvkm/engine/sec2/gp108.o`, `nvkm-y += nvkm/engine/sec2/tu102.o`, `nvkm-y += nvkm/engine/sec2/ga102.o`, `nvkm-y += nvkm/engine/sec2/r535.o`.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 6 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `nvkm-y += nvkm/engine/sec2/base.o`, `nvkm-y += nvkm/engine/sec2/gp102.o`, `nvkm-y += nvkm/engine/sec2/gp108.o`, `nvkm-y += nvkm/engine/sec2/tu102.o`, `nvkm-y += nvkm/engine/sec2/ga102.o`, `nvkm-y += nvkm/engine/sec2/r535.o`.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- Integrates with `nvkm_engine_ctor()`, Falcon queues, `nvkm_firmware_load()`, and ACR bootstrap ownership for SEC2-managed falcons.
- Chip-specific constructors (`*_sec2_new`) are selected by the nouveau device table outside this subset and all converge on the private SEC2 function table.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
