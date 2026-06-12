# Research: sources/linux/drivers/media/pci/ivtv/ivtv-queue.c

## Purpose
Manages ivtv stream buffer queues and stream buffer allocation/freeing. It provides the queue mechanics used by file I/O, interrupt DMA scheduling, and stream cleanup.

## Important APIs/Data Structures
Exports `ivtv_buf_copy_from_user`, `ivtv_buf_swap`, `ivtv_queue_init`, `ivtv_enqueue`, `ivtv_dequeue`, `ivtv_queue_move`, `ivtv_flush_queues`, `ivtv_stream_alloc`, and `ivtv_stream_free`. Main structures are `struct ivtv_stream`, `struct ivtv_buffer`, `struct ivtv_queue`, SG host arrays, and DMA handles.

## Control Flow
Queues track list membership, buffer count, total length, and bytes used under `s->qlock`. `ivtv_queue_move` moves enough bytes from one queue to another, optionally stealing whole DMA transfer groups to avoid partial frames. Allocation creates SG metadata, maps SG arrays and buffers for DMA when needed, and initially enqueues all buffers to `q_free`. Freeing flushes all queues to `q_free`, unmaps DMA, and releases memory.

## Dependencies
Depends on kernel lists, spinlocks, user copy helpers, byte swapping, allocation APIs, DMA mapping APIs, and ivtv stream metadata from `ivtv-driver.h`.

## Integration Points
IRQ code moves buffers among `q_free`, `q_predma`, `q_dma`, and `q_full`. Fileops consume `q_full` and return buffers. Stream setup/cleanup calls allocation/free.

## Risks
Queue counters must match list contents or DMA scheduling will underflow/overflow. The steal path must preserve shared `dma_xfer_cnt` groups to avoid splitting frames. DMA maps must be unmapped exactly once.

## Test/Build Signals
Build should catch SG type mismatches. Runtime signals include stable buffer accounting in `VIDIOC_LOG_STATUS`, no `-ENOMEM` when buffers are available, and clean unload with DMA debug tools enabled.
