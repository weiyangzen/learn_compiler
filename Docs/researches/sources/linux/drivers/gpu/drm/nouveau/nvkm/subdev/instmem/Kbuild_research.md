# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/Kbuild

## Purpose
Adds instance-memory implementations to the Nouveau nvkm build, including common core and generation-specific backends.

## Important APIs/Data Structures
Uses `nvkm-y +=` entries for `base.o`, `nv04.o`, `nv40.o`, `nv50.o`, `gk20a.o`, and `gh100.o`.

## Control Flow
Kbuild has no runtime flow. It contributes the listed object files to the nvkm build so device tables can link generation constructors.

## Dependencies
Depends on the parent Nouveau Kbuild and successful compilation of all listed instmem source files.

## Integration Points
Build graph integration point for instance-memory backends, including the two files in this work item plus older backends outside the subset.

## Risks
Build-list drift causes unresolved constructors or stale object references. Since instmem is foundational for GPU contexts, missing objects surface broadly.

## Test/Build Signals
Successful Nouveau build/link is the validation signal; unresolved instmem constructor symbols indicate Kbuild issues.
