# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/nvfw/Kbuild

## Purpose
- Build manifest for nouveau firmware-format parsers and dump helpers.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `nvkm-y += nvkm/nvfw/fw.o`, `nvkm-y += nvkm/nvfw/hs.o`, `nvkm-y += nvkm/nvfw/ls.o`, `nvkm-y += nvkm/nvfw/acr.o`, `nvkm-y += nvkm/nvfw/flcn.o`.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 5 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `nvkm-y += nvkm/nvfw/fw.o`, `nvkm-y += nvkm/nvfw/hs.o`, `nvkm-y += nvkm/nvfw/ls.o`, `nvkm-y += nvkm/nvfw/acr.o`, `nvkm-y += nvkm/nvfw/flcn.o`.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- Consumed by Falcon firmware and ACR low-secure/high-secure loading paths to validate offsets and interpret signed firmware blobs.
- Dump helpers use NVKM subdev logging so malformed firmware metadata is visible during driver bring-up.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
