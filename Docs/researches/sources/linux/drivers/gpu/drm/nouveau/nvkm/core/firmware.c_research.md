# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/firmware.c

## Purpose
Loads NVIDIA firmware blobs and wraps firmware images as NVKM memory objects suitable for GPU mapping or DMA upload.

## Important APIs/data structures
Exports firmware load/get/put/blob helpers plus `nvkm_firmware_ctor()` and `nvkm_firmware_dtor()`. Data structures include `struct nvkm_firmware`, `struct nvkm_blob`, firmware image type enum, embedded `nvkm_memory`, scatterlist/scatter-gather table, and DMA address.

## Control flow
Load helpers build `nvidia/<chip>/<name>[-ver].bin` paths and request firmware. Constructor copies firmware into RAM, noncoherent DMA memory, or vmalloc-backed scatter-gather memory depending on type, maps SG tables for DMA when needed, and initializes a memory interface. Destructor reverses allocation/mapping based on type.

## Dependencies
Depends on Linux firmware loader, DMA APIs, scatterlist APIs, NVKM memory/VMM mapping, device chip names, and Tegra target selection.

## Integration points
Firmware-backed memory can be mapped into GPU VMMs through the `nvkm_memory_func` map callback. Engine/subdevice firmware loaders use the blob helpers.

## Risks
Firmware path construction depends on lowercased chip names and fixed buffer sizes. DMA/SGT construction has multiple partial-failure paths. `addr()` is only valid for DMA image type and asserts otherwise.

## Test/build signals
Runtime tests include firmware-present/missing paths, RAM/DMA/SGT image construction, VMM mapping of firmware memory, and destructor cleanup after allocation failures.
