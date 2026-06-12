# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-mem.c

## Purpose
This file wraps DMA-contiguous memory allocation/free for DELTA hardware and firmware-visible buffers.

## Important APIs/data structures
It exports `hw_alloc` and `hw_free`, operating on `struct delta_ctx` and `struct delta_buf`. `delta_buf` stores size, virtual address, DMA physical address, debug name, and DMA attributes.

## Control flow
`hw_alloc` calls `dma_alloc_attrs` with `DMA_ATTR_WRITE_COMBINE`, fills the supplied buffer descriptor, logs the allocation, and increments `ctx->sys_errors` on failure. `hw_free` logs and releases the buffer with matching attributes.

## Dependencies
The file depends on the Linux DMA API and `delta.h`/`delta-mem.h`. It uses the `struct device` stored in `ctx->dev`.

## Integration points
`delta-ipc.c` allocates the shared IPC command buffer through this helper. Codec implementations can use the same wrapper for firmware-visible scratch or parameter buffers.

## Risks
Callers must not pass an uninitialized or already-freed `delta_buf` to `hw_free`. Size and attributes must match allocation. Since allocation is write-combined, CPU access patterns should remain suitable for command/status buffers.

## Test/build signals
Build signal is linkage into `st-delta`. Runtime signals include successful DMA allocation for IPC buffers, correct physical addresses passed to firmware, and no leaks or double frees during decoder close/error paths.
