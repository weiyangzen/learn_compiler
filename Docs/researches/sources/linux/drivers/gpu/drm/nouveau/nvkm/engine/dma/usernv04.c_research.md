# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv04.c

## Purpose
Encodes NV04-era DMA object descriptors, including legacy VM cloning behavior for old MMU hardware and 16-byte descriptor binding.

## Important APIs and Data Structures
Important APIs are `nv04_dmaobj_new`, `nv04_dmaobj_bind`, and `nv04_dmaobj_func`. `struct nv04_dmaobj` embeds the base object and stores `clone`, `flags0`, and `flags2`. It uses the base target/access mapping from `nvkm_dmaobj_ctor` and may inspect `device->mmu->func`.

## Control Flow
Creation calls the common constructor, converts VM targets to PCI/RW and enables clone mode for the `nv04_mmu`, then encodes target and access bits. Binding optionally wraps or reads the legacy page table to clone a VM mapping, computes offset, adjust, and length, allocates a 16-byte GPU object, and writes flags, length, and duplicated offset words.

## Dependencies
Dependencies are `user.h`, core GPU object helpers, framebuffer definitions, MMU/VMM headers, and NVIF class constants.

## Integration Points
The NV04 DMA constructor selects this encoder for early GPUs. The descriptors are consumed by legacy FIFO RAMFC/RAMHT paths, especially `nv04.c` and `nv10.c` FIFO channel setup.

## Risks
Clone mode depends on the structure of the old MMU page table and uses fixed offsets into page-table memory. Start/limit arithmetic narrows length to `u32`, matching hardware but sensitive to invalid ranges already screened by the base constructor. Access encoding rejects VM access after VM targets are converted.

## Test and Build Signals
Build signals are references to `nv04_mmu` and GPU object helpers resolving. Runtime signals are working DMA channels on NV04/NV10-class hardware and correct behavior for VM-backed push buffers on old MMU implementations.
