# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergv100.c

## Purpose
Encodes GV100 DMA object descriptors for Volta-era hardware. It writes start and limit as 56-bit byte addresses shifted by 8 and supports only concrete VRAM/PCI/PCI_NOSNOOP targets, not VM targets.

## Important APIs and Data Structures
Important APIs are `gv100_dmaobj_new`, `gv100_dmaobj_bind`, and `gv100_dmaobj_func`. `struct gv100_dmaobj` embeds `struct nvkm_dmaobj` and stores `flags0`. It reuses the `gf119_dma_v0`-shaped argument for page and kind flags.

## Control Flow
Creation allocates the object, calls `nvkm_dmaobj_ctor`, parses optional generation payload or applies defaults, normalizes kind/page to boolean flags, sets read-write flags, and encodes the target selector. Binding allocates a 24-byte GPU object and writes flags plus lower/upper halves of shifted start and limit.

## Dependencies
Dependencies are `user.h`, core client/GPU object helpers, framebuffer target definitions, and NVIF DMA ABI constants for page flags.

## Integration Points
The GV100 DMA engine constructor selects this encoder. The generated descriptors integrate with Volta channel and engine paths that still use DMA objects for memory windows or push-buffer representation.

## Risks
Unlike GF119, VM target is rejected. Callers relying on VM-target DMA objects must choose an older encoder or a different path. The kind/page argument is reduced to boolean state, so nonzero values are equivalent at descriptor level.

## Test and Build Signals
Build signals are successful compilation with `gv100_dma_new`. Runtime signals are accepted GV100 descriptors for VRAM and PCI targets, and expected `-EINVAL` for unsupported VM targets.
