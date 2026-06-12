# Research: sources/linux/drivers/gpu/drm/radeon/evergreen_dma.c

## Purpose

`evergreen_dma.c` implements Evergreen/Cayman async DMA ring support for fences, indirect buffer scheduling, GPU memory copies, and DMA lockup detection. It is the runtime DMA command emitter counterpart to the parser logic in `evergreen_cs.c`.

## Important APIs/Data Structures

- `evergreen_dma_fence_ring_emit()` emits a DMA fence sequence write, trap interrupt packet, and HDP coherency flush.
- `evergreen_dma_ring_ib_execute()` schedules an indirect buffer on the DMA ring and optionally writes the next read pointer for writeback tracking.
- `evergreen_copy_dma()` copies GPU pages from one GPU address to another using the DMA engine and returns a `struct radeon_fence`.
- `evergreen_dma_is_lockup()` checks whether soft reset state reports a DMA reset condition and then asks the ring lockup detector.
- Core structures are `struct radeon_device`, `struct radeon_ring`, `struct radeon_fence`, `struct radeon_ib`, and `struct radeon_sync`.

## Control Flow

Fence emission writes a `DMA_PACKET_FENCE` pointing at the ring fence driver's GPU address, writes the fence sequence number, emits `DMA_PACKET_TRAP` for interrupt signaling, and writes `HDP_MEM_COHERENCY_FLUSH_CNTL` through `DMA_PACKET_SRBM_WRITE`.

IB execution first handles writeback-enabled rings by calculating a future read pointer, aligning it to the DMA ring's required position, and writing that pointer to `ring->next_rptr_gpu_addr`. It then pads the ring with NOP packets until the indirect-buffer packet ends on an eight-DW boundary, emits `DMA_PACKET_INDIRECT_BUFFER`, and writes the aligned IB GPU address plus length/high-address fields.

`evergreen_copy_dma()` creates a sync object, calculates the total copy size in dwords from GPU page count, splits work into chunks no larger than `0xfffff` dwords, locks enough ring space, synchronizes against the reservation object, emits one `DMA_PACKET_COPY` per chunk, emits a fence, commits the ring, and attaches the sync object to the fence. Error paths undo the ring lock or free sync state.

Lockup detection calls `evergreen_gpu_check_soft_reset()`. If the DMA reset bit is absent, it refreshes ring lockup accounting and returns false; otherwise it delegates to `radeon_ring_test_lockup()`.

## Dependencies

The file includes `radeon.h`, `radeon_asic.h`, `evergreen.h`, and `evergreend.h`. It depends on DMA packet macros such as `DMA_PACKET()`, `DMA_PACKET_COPY`, `DMA_PACKET_FENCE`, `DMA_PACKET_INDIRECT_BUFFER`, `DMA_PACKET_TRAP`, and `DMA_PACKET_SRBM_WRITE`; ring helpers such as `radeon_ring_write()`, `radeon_ring_lock()`, `radeon_ring_unlock_commit()`, and `radeon_ring_unlock_undo()`; fence helpers; sync helpers; and soft-reset/lockup helpers.

## Integration Points

This file plugs into the Radeon ASIC copy and DMA ring callbacks. `evergreen_copy_dma()` is used by Radeon TTM buffer movement when the ASIC copy callback selects the DMA ring. Fence emission integrates with `rdev->fence_drv` and ring interrupt handling. IB execution integrates with the scheduler path that submits DMA indirect buffers to `rdev->ring[ib->ring]`.

## Risks

The main correctness risks are ring padding/alignment mistakes, incorrect address masking, insufficient ring space reservation, and copy-size chunking errors. Fence emission must write the correct sequence address and flush HDP coherency or CPU/GPU synchronization can become unreliable. Error paths must preserve ring state when fence emission fails. `evergreen_copy_dma()` assumes offsets and sizes are valid for the caller's BO movement context; parser-side checks live elsewhere.

## Test/Build Signals

Build signals include successful compilation with DMA packet and ring helper definitions. Runtime signals include DMA-based BO moves completing with returned fences, fence interrupts firing after `DMA_PACKET_TRAP`, no ring lockups under copy load, and correct behavior with writeback both enabled and disabled. Error-path tests would exercise ring lock failure and fence emit failure.
