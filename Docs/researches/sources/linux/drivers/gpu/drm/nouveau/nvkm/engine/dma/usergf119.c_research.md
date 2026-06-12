# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf119.c

## Purpose
Encodes GF119 DMA object descriptors, using a compact flags word plus start and limit shifted by 8 bits. It covers pitch and VM defaults and handles the limited target support known for this generation.

## Important APIs and Data Structures
Important APIs are `gf119_dmaobj_new`, `gf119_dmaobj_bind`, and `gf119_dmaobj_func`. `struct gf119_dmaobj` embeds `struct nvkm_dmaobj` and stores `flags0`. It parses `struct gf119_dma_v0` for kind and page size or defaults based on whether the base target is VM.

## Control Flow
Creation calls the common constructor, unpacks optional GF119 payload, validates the page flag, builds `flags0` from kind and page fields, and adds the VRAM target bits when applicable. Binding allocates 24 bytes, writes `flags0`, `start >> 8`, `limit >> 8`, and reserved zeros.

## Dependencies
Dependencies are `user.h`, core client/GPU object helpers, framebuffer definitions, and NVIF GF119 DMA ABI constants.

## Integration Points
The GF119 DMA engine constructor selects this encoder. It is used by channel/object setup paths that need a GPU DMA descriptor compatible with later Fermi hardware.

## Risks
The comments state that real VM/PCI descriptors are not fully known and are only used to represent push buffers on these chipsets. That makes target handling intentionally incomplete and risky to extend without hardware validation. Page values above one are rejected.

## Test and Build Signals
Build signals are successful linkage with `gf119_dma_new`. Runtime signals are valid VRAM descriptors and continued push-buffer operation for VM/PCI placeholder cases.
