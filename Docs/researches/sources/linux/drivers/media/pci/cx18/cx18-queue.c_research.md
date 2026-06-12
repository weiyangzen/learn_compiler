# Research: sources/linux/drivers/media/pci/cx18/cx18-queue.c

## Purpose
Implements cx18 stream buffer and Memory Descriptor List (MDL) queue management. It allocates DMA-backed stream buffers, attaches buffers to firmware-visible MDL entries in the System Control Block, moves MDLs through idle/free/busy/full queues, and converts firmware completion notifications back into CPU-readable buffers.

## Important APIs/Data Structures
Key APIs include `cx18_queue_init`, `_cx18_enqueue`, `cx18_dequeue`, `cx18_queue_get_mdl`, `cx18_flush_queues`, `cx18_unload_queues`, `cx18_load_queues`, `cx18_stream_alloc`, and `cx18_stream_free`. The file operates on `struct cx18_stream`, `struct cx18_queue`, `struct cx18_mdl`, `struct cx18_buffer`, and firmware `struct cx18_mdl_ent` entries under `cx->scb->cpu_mdl`.

## Control Flow
Allocation creates one MDL and one DMA buffer per configured stream buffer, queues MDLs on `q_idle`, and records buffers in `buf_pool`. `cx18_load_queues` groups buffers into MDLs, writes their DMA addresses and lengths into SCB MDL slots, and moves complete MDLs to `q_free`. Runtime code submits MDLs to firmware through stream helpers, then `cx18_queue_get_mdl` finds a completed busy MDL by firmware id, syncs its buffers for CPU access, marks non-TS data for byte swapping, and recovers skipped MDLs.

## Dependencies
Depends on cx18 driver definitions, stream helpers, SCB layout, I/O helpers, Linux list/spinlock/atomic primitives, and PCI DMA APIs such as `dma_map_single`, `dma_sync_single_for_cpu`, and `dma_unmap_single`.

## Integration Points
Used by `cx18-streams.c` for capture startup, firmware queue loading, stop cleanup, and MDL rotation. VBI and file-operation paths consume full MDLs after this file has synchronized and sized buffers.

## Risks
Queue accounting mixes atomic depth counters with lock-protected lists, so incorrect locking or direct list manipulation can desynchronize queue depth and bytes used. `q_busy` is capped at `CX18_MAX_FW_MDLS_PER_STREAM`; changing that limit must match firmware behavior. `cx18_load_queues` relies on enough SCB reserved space and on streams being quiescent when reconfiguring `buf_pool`.

## Test/Build Signals
Build coverage comes through the cx18 driver object. Runtime signals include buffer allocation failures, SCB overflow errors, skipped-MDL warnings, DMA mapping errors, and successful capture data flow through V4L2/DVB reads.
