# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv50.c

## Purpose
Encodes NV50 DMA object descriptors, adding NV50-specific privilege, partition, compression, and kind fields on top of the common DMA object range/target/access state.

## Important APIs and Data Structures
Important APIs are `nv50_dmaobj_new`, `nv50_dmaobj_bind`, and `nv50_dmaobj_func`. `struct nv50_dmaobj` embeds `struct nvkm_dmaobj` and stores `flags0` and `flags5`. It parses `struct nv50_dma_v0` or applies pitch/VM defaults.

## Control Flow
Creation calls `nvkm_dmaobj_ctor`, unpacks optional NV50 generation data, validates privilege, partition, compression, and kind ranges, composes flags from compression, kind, privilege, class, target, and access, and stores partition in `flags5`. Binding allocates a 24-byte descriptor and writes flags, lower/upper start and limit fields, a reserved zero, and `flags5`.

## Dependencies
Dependencies are `user.h`, core client/GPU object helpers, framebuffer target definitions, and NVIF NV50 DMA ABI constants.

## Integration Points
The NV50 DMA engine constructor selects this encoder. It feeds the G80/G9x/GT2xx FIFO and engine object paths that bind DMA objects into channel context memory.

## Risks
Descriptor bit packing is dense and hardware-specific. Kind is limited to 7 bits, and invalid partition/compression values are rejected. Defaults differ for VM and non-VM targets; changing them can break legacy channel setup.

## Test and Build Signals
Build signals are successful linkage with `nv50_dma_new`. Runtime signals are accepted NV50 DMA descriptors for pitch and VM objects and stable FIFO channel initialization on NV50-family GPUs.
