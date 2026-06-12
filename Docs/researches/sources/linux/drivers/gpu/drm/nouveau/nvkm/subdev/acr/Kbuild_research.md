# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/acr/Kbuild

## Purpose
- Build manifest for the ACR subdevice common code, low-secure firmware support, and chip-generation implementations.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `nvkm-y += nvkm/subdev/acr/base.o`, `nvkm-y += nvkm/subdev/acr/lsfw.o`, `nvkm-y += nvkm/subdev/acr/gm200.o`, `nvkm-y += nvkm/subdev/acr/gm20b.o`, `nvkm-y += nvkm/subdev/acr/gp102.o`, `nvkm-y += nvkm/subdev/acr/gp108.o`, `nvkm-y += nvkm/subdev/acr/gv100.o`, `nvkm-y += nvkm/subdev/acr/gp10b.o`, `nvkm-y += nvkm/subdev/acr/tu102.o`, `nvkm-y += nvkm/subdev/acr/ga100.o`, `nvkm-y += nvkm/subdev/acr/ga102.o`.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 11 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `nvkm-y += nvkm/subdev/acr/base.o`, `nvkm-y += nvkm/subdev/acr/lsfw.o`, `nvkm-y += nvkm/subdev/acr/gm200.o`, `nvkm-y += nvkm/subdev/acr/gm20b.o`, `nvkm-y += nvkm/subdev/acr/gp102.o`, `nvkm-y += nvkm/subdev/acr/gp108.o`, `nvkm-y += nvkm/subdev/acr/gv100.o`, `nvkm-y += nvkm/subdev/acr/gp10b.o`, `nvkm-y += nvkm/subdev/acr/tu102.o`, `nvkm-y += nvkm/subdev/acr/ga100.o`, plus 1 more.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- Coordinates with SEC2, PMU, Falcon firmware loading, memory allocation, and WPR protected-memory setup.
- Provides `nvkm_acr_bootstrap_falcons()` and managed-falcon queries used by other engine initialization paths.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
