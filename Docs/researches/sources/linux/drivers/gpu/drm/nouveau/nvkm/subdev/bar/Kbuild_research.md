# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bar/Kbuild

## Purpose
- Build manifest for BAR subdevice common code and NV50/G84/GF100/GK20A/GM107/GM20B/TU102 variants.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `nvkm-y += nvkm/subdev/bar/base.o`, `nvkm-y += nvkm/subdev/bar/nv50.o`, `nvkm-y += nvkm/subdev/bar/g84.o`, `nvkm-y += nvkm/subdev/bar/gf100.o`, `nvkm-y += nvkm/subdev/bar/gk20a.o`, `nvkm-y += nvkm/subdev/bar/gm107.o`, `nvkm-y += nvkm/subdev/bar/gm20b.o`, `nvkm-y += nvkm/subdev/bar/tu102.o`.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 8 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `nvkm-y += nvkm/subdev/bar/base.o`, `nvkm-y += nvkm/subdev/bar/nv50.o`, `nvkm-y += nvkm/subdev/bar/g84.o`, `nvkm-y += nvkm/subdev/bar/gf100.o`, `nvkm-y += nvkm/subdev/bar/gk20a.o`, `nvkm-y += nvkm/subdev/bar/gm107.o`, `nvkm-y += nvkm/subdev/bar/gm20b.o`, `nvkm-y += nvkm/subdev/bar/tu102.o`.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- Provides BAR1/BAR2 VMM accessors used by memory managers, channels, display/software-engine semaphore paths, and GPU-object mapping code.
- Chip variants install `nvkm_bar_func` hooks used by the common BAR subdevice wrapper.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
