# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/Kbuild

## Purpose
Aggregates NVKM engine build fragments and base engine helper objects for Nouveau.

## Important APIs/data structures
The fragment appends `nvkm/engine/falcon.o` and `nvkm/engine/xtensa.o`, then includes Kbuild files for BSP, CE, cipher, device, display, DMA, FIFO, graphics, media, security, software, VIC, and VP engines.

## Control flow
Included by `nvkm/Kbuild`; each nested include appends generation-specific engine implementations to `nvkm-y`.

## Dependencies
Depends on all referenced engine subdirectories and their Kbuild fragments being present under `$(src)/nvkm/engine`.

## Integration points
Build-level root for NVKM engines. The BSP and CE files in this work item are included through this fragment.

## Risks
Removing an include drops an entire engine family. Adding engine code without a fragment include leaves it unlinked.

## Test/build signals
Full Nouveau build verifies all engine fragments parse and link. Missing object errors identify stale paths or omitted sources.
