# Research: sources/linux/drivers/media/pci/cx18/cx18-queue.h

## Purpose
Declares the cx18 queue, buffer synchronization, byte-swap, MDL reconfiguration, and stream buffer allocation interfaces used by the cx18 capture pipeline.

## Important APIs/Data Structures
The header exports inline helpers `cx18_buf_sync_for_cpu`, `cx18_buf_sync_for_device`, `cx18_mdl_sync_for_device`, `cx18_mdl_swap`, `cx18_enqueue`, and `cx18_push`. Non-inline APIs include `_cx18_mdl_sync_for_device`, `cx18_buf_swap`, `_cx18_mdl_swap`, `_cx18_enqueue`, `cx18_queue_init`, `cx18_dequeue`, `cx18_queue_get_mdl`, `cx18_flush_queues`, `cx18_unload_queues`, `cx18_load_queues`, `cx18_stream_alloc`, and `cx18_stream_free`.

## Control Flow
Callers use the inline wrappers for the common single-buffer MDL case and fall back to out-of-line helpers for multi-buffer MDLs. Enqueue wrappers distinguish FIFO insertion (`cx18_enqueue`) from LIFO insertion (`cx18_push`) while sharing `_cx18_enqueue`.

## Dependencies
Relies on `struct cx18_stream`, `struct cx18_buffer`, and `struct cx18_mdl` from the core cx18 driver headers, plus Linux DMA synchronization and list helpers.

## Integration Points
Included by stream startup/stop code, VBI processing, file operations, and interrupt/workqueue paths that recycle firmware buffers. It is the public contract for `cx18-queue.c`.

## Risks
The inline DMA helpers assume `buf->dma_handle`, `s->buf_size`, and `s->dma` are valid for the whole buffer. The single-buffer fast paths depend on `mdl->buf_list` being initialized and nonempty.

## Test/Build Signals
Compile failures here usually indicate mismatched cx18 structure definitions or DMA API changes. Runtime validation is indirect through capture, VBI, and DVB stream operation.
