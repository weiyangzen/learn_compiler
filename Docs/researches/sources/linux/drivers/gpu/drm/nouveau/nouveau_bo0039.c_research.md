# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo0039.c

## Purpose
Provides NV04-era `NV039` MemoryToMemoryFormat setup and copy commands for accelerated BO migration on older DMA-object based hardware.

## Important APIs/Data Structures
Exports `nv04_bo_move_m2mf` and `nv04_bo_move_init`. The helper `nouveau_bo_mem_ctxdma` chooses `NvDmaTT` for TT memory or the channel VRAM ctxdma handle otherwise. Uses `struct nouveau_channel`, `struct ttm_buffer_object`, `struct ttm_resource`, `struct nvif_push`, and class macros from `cl0039.h`.

## Control Flow
Initialization writes `SET_OBJECT` and the notifier ctxdma. Move setup selects source/destination ctxdma handles and byte offsets from TTM resources. The copy loops over pages in chunks capped at 2047 lines, emits source/destination offsets, pitch, line length/count, format, notify mode, and a no-op launch/flush marker.

## Dependencies
Depends on `nouveau_bo.h`, `nouveau_dma.h`, `nouveau_drv.h`, `nvif/push006c.h`, and `NV039` method definitions.

## Integration Points
`nouveau_bo_move_init` in `nouveau_bo.c` selects this implementation when it can create class `0x0039`. It runs on the kernel channel prepared by `nouveau_drm.c` acceleration setup.

## Risks
Offsets are 32-bit, matching the old hardware model. Correct ctxdma selection is essential for TT versus VRAM copies. The loop assumes page-sized pitch and page-count sizing, so unusual resource sizing depends on TTM's page alignment.

## Test/Build Signals
Build signal is availability of `NV039` macros and old push helpers. Runtime signal is the log selecting `M2MF` for buffer copies on supported pre-NV50 GPUs, with successful VRAM/GART BO migration and no notifier setup failures.
