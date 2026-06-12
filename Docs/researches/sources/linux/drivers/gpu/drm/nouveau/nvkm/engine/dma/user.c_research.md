# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/user.c

## Purpose
Implements the common user DMA object base: NVIF argument unpacking, target/access validation, object lifetime, lookup, and delegation to generation-specific descriptor binding.

## Important APIs and Data Structures
Key APIs are `nvkm_dmaobj_ctor`, `nvkm_dmaobj_search`, `nvkm_dmaobj_bind`, and `nvkm_dmaobj_dtor`. Important structures are `struct nvkm_dmaobj`, `struct nvkm_dmaobj_func`, `struct nvkm_dma`, `struct nvkm_object`, `struct nvkm_gpuobj`, and NVIF `struct nv_dma_v0` arguments. It converts NVIF target/access constants into internal `NV_MEM_TARGET_*` and `NV_MEM_ACCESS_*` values.

## Control Flow
Construction initializes the embedded NVKM object, logs and unpacks the base DMA arguments, stores target, access, start, and limit, rejects inverted ranges, maps target constants, maps access constants, and returns the remaining argument buffer to generation-specific constructors. Binding later calls the object's generation-specific `func->bind` to write the hardware descriptor.

## Dependencies
Dependencies are `user.h`, core client and GPU object helpers, framebuffer target definitions, NVIF `cl0002`, and `nvif_unpack`.

## Integration Points
All generation-specific user files call `nvkm_dmaobj_ctor` before parsing generation extensions. FIFO/channel code later uses the embedded object bind operation when DMA objects are placed into RAMFC, RAMHT, or channel context memory.

## Risks
The base constructor is the choke point for ABI compatibility. Incorrect target/access mapping would affect every generation. It accepts `NV_DMA_V0_ACCESS_VM` only as an internal VM-style access and leaves exact support to later code. Start/limit validation prevents simple overflow ordering errors but not all descriptor alignment constraints.

## Test and Build Signals
Build signals are successful compilation with NVIF DMA ABI definitions. Runtime signals are correct rejection of unsupported targets/access modes, successful creation of DMA objects with remaining generation-specific payloads, and valid bind callbacks during channel creation.
