# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/falcon/Kbuild

## Purpose
- Build manifest for common Falcon microcontroller support, queue handling, firmware loading, and chip-specific register helpers.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `nvkm-y += nvkm/falcon/base.o`, `nvkm-y += nvkm/falcon/cmdq.o`, `nvkm-y += nvkm/falcon/fw.o`, `nvkm-y += nvkm/falcon/msgq.o`, `nvkm-y += nvkm/falcon/qmgr.o`, `nvkm-y += nvkm/falcon/v1.o`, `nvkm-y += nvkm/falcon/gm200.o`, `nvkm-y += nvkm/falcon/gp102.o`, `nvkm-y += nvkm/falcon/tu102.o`, `nvkm-y += nvkm/falcon/ga100.o`, `nvkm-y += nvkm/falcon/ga102.o`.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 11 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `nvkm-y += nvkm/falcon/base.o`, `nvkm-y += nvkm/falcon/cmdq.o`, `nvkm-y += nvkm/falcon/fw.o`, `nvkm-y += nvkm/falcon/msgq.o`, `nvkm-y += nvkm/falcon/qmgr.o`, `nvkm-y += nvkm/falcon/v1.o`, `nvkm-y += nvkm/falcon/gm200.o`, `nvkm-y += nvkm/falcon/gp102.o`, `nvkm-y += nvkm/falcon/tu102.o`, `nvkm-y += nvkm/falcon/ga100.o`, plus 1 more.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- Shared by SEC2, ACR high-secure firmware loading, and other falcon-backed engines that need memory transfer, reset, firmware boot, or queue services.
- The callback tables in chip files are installed into engine/subdev-specific Falcon instances.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
