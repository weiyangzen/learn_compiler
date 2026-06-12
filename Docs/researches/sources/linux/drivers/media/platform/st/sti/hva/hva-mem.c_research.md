# Research: sources/linux/drivers/media/platform/st/sti/hva/hva-mem.c

## Purpose
This file provides HVA encoder DMA buffer allocation and free helpers for hardware-visible private buffers.

## Important APIs/data structures
It exports `hva_mem_alloc` and `hva_mem_free`, operating on `struct hva_ctx` and `struct hva_buffer`. Allocated buffers record size, virtual address, DMA physical address, and name.

## Control flow
`hva_mem_alloc` allocates a managed buffer descriptor, then allocates write-combined DMA memory. On success it fills the descriptor and returns it to the caller; on failure it increments `ctx->sys_errors` and cleans up descriptor memory. `hva_mem_free` releases DMA memory and frees the descriptor.

## Dependencies
The file depends on `hva.h`, `hva-mem.h`, the Linux DMA API, and device-managed allocation APIs. It obtains the device through `ctx_to_dev(ctx)`.

## Integration points
`hva-h264.c` uses these helpers for H.264 scratch/reference/reconstruction buffers needed by hardware task descriptors.

## Risks
Allocation size calculations are caller-owned, so undersized buffers can cause hardware overwrite or encode failure. The helper uses `DMA_ATTR_WRITE_COMBINE`; CPU readback expectations should be limited. Callers must free each returned buffer once.

## Test/build signals
Runtime signals include successful allocation during H.264 open, correct physical addresses in hardware tasks, no `sys_errors` increments, and all buffers freed during close/error paths.
