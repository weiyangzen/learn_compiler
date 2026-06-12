# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf100.c

## Purpose
Encodes GF100/Fermi DMA object descriptors. It extends the common DMA object with kind, privilege, target, access, and an auxiliary flags word, then writes a 24-byte GPU descriptor when bound.

## Important APIs and Data Structures
Important APIs are `gf100_dmaobj_new`, `gf100_dmaobj_bind`, and the `gf100_dmaobj_func` table. `struct gf100_dmaobj` embeds `struct nvkm_dmaobj` and stores `flags0` and `flags5`. It parses `struct gf100_dma_v0` when present and falls back to pitch or VM defaults when the generation payload is empty.

## Control Flow
Creation allocates the object, invokes `nvkm_dmaobj_ctor`, unpacks optional GF100 arguments, validates privilege, composes `flags0` from kind, privilege, class, target, and access bits, and stores unknown/default bits in `flags5`. Binding allocates a 24-byte `nvkm_gpuobj`, maps it, writes flags, lower and upper start/limit fields, zeros reserved words, writes `flags5`, and unmaps.

## Dependencies
Dependencies are `user.h`, core client/GPU object helpers, framebuffer memory target definitions, and NVIF GF100 DMA ABI constants from `cl0002`.

## Integration Points
The GF100 DMA engine constructor in `gf100.c` selects this encoder. FIFO channels or engine objects bind the resulting DMA object into GPU-visible descriptor memory.

## Risks
The descriptor format is bitfield-heavy. The `unkn` default is explicitly not fully explained, so changing default behavior can break non-VM pitch objects. Access handling treats write-only and read-write the same at descriptor level, matching hardware expectations but worth preserving.

## Test and Build Signals
Build signals are GF100 DMA ABI constants resolving and descriptor writes compiling. Runtime signals are successful push buffer and memory DMA object creation on Fermi-class GPUs, with hardware accepting the 24-byte descriptor.
