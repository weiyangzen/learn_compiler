# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/base.c

## Purpose
Implements the common DMA engine object and class exposure for DMA objects. It creates `nvkm_dma`, exposes memory-direction DMA classes to base and FIFO object spaces, and delegates object construction to generation-specific `class_new` callbacks.

## Important APIs and Data Structures
Important APIs are `nvkm_dma_new_`, `nvkm_dma_oclass_new`, `nvkm_dma_oclass_base_get`, and `nvkm_dma_oclass_fifo_get`. Key data structures are `struct nvkm_dma`, `struct nvkm_dma_func`, `struct nvkm_dmaobj`, `struct nvkm_engine_func`, `struct nvkm_device_oclass`, and the `nvkm_dma_sclass` array containing `NV_DMA_FROM_MEMORY`, `NV_DMA_TO_MEMORY`, and `NV_DMA_IN_MEMORY`.

## Control Flow
A generation constructor allocates `struct nvkm_dma`, stores its function table, and calls `nvkm_engine_ctor`. Class enumeration exposes the three DMA classes. Object construction calls `dma->func->class_new`, receives a `struct nvkm_dmaobj`, and returns its embedded `nvkm_object` to the caller.

## Dependencies
Dependencies are `priv.h`, core client definitions, FIFO engine interfaces, and NVIF class constants. It relies on each generation file supplying a valid `class_new` function.

## Integration Points
The DMA engine integrates with FIFO channel setup because channels bind DMA objects into RAMFC or engine object tables. It also exposes base device classes so clients can create DMA objects through standard NVIF object paths.

## Risks
The common layer does little validation beyond class indexing and assumes generation callbacks return initialized objects. Incorrect `oclass->engine` or a NULL `class_new` would fail at runtime. Since the destructor simply returns the allocated object, lifetime must match the NVKM engine framework expectations.

## Test and Build Signals
Build signals are successful linkage with all `*_dma_new` and `*_dmaobj_new` functions. Runtime signals are clients being able to enumerate three DMA classes and create generation-appropriate DMA objects for FIFO push buffers or memory mappings.
