# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/ce/Kbuild

## Purpose
Lists copy engine implementations for multiple GPU generations.

## Important APIs/data structures
Appends generation-specific CE objects from GT215 through GB202 to `nvkm-y`.

## Control flow
Included by `nvkm/engine/Kbuild`; each listed `.o` is compiled and linked into the Nouveau NVKM engine set.

## Dependencies
Depends on all listed CE source files and shared CE engine headers. The firmware data header in this work item is consumed by CE implementation code outside this file.

## Integration points
Build integration for NVKM copy engines selected by device tables.

## Risks
Omitting a generation source breaks copy engine support for that hardware. Adding a new CE source requires updating this list.

## Test/build signals
Full build confirms object availability. Runtime copy-engine init on supported generations validates correct inclusion.
