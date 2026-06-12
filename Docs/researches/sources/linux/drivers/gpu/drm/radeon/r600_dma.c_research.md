# Research: sources/linux/drivers/gpu/drm/radeon/r600_dma.c

## Purpose

`r600_dma.c` implements runtime support for the R600 through Evergreen asynchronous DMA engine. It starts and stops the DMA ring, reads and writes ring pointers, emits fences and semaphores, schedules DMA indirect buffers, tests ring/IB operation, detects lockups, and provides a DMA-backed GPU page copy helper for Radeon memory management.

## Important APIs/Data Structures

- `r600_dma_get_rptr()`, `r600_dma_get_wptr()`, and `r600_dma_set_wptr()` expose ring pointer callbacks.
- `r600_dma_resume()`, `r600_dma_stop()`, and `r600_dma_fini()` control DMA ring lifecycle.
- `r600_dma_ring_test()` and `r600_dma_ib_test()` submit simple DMA writes to writeback memory and poll/fence for completion.
- `r600_dma_fence_ring_emit()` writes fence sequence data and emits a trap interrupt packet.
- `r600_dma_semaphore_ring_emit()` emits DMA semaphore wait/signal packets.
- `r600_dma_ring_ib_execute()` emits an indirect-buffer packet with the DMA ring's required alignment.
- `r600_copy_dma()` emits chunked DMA copy packets for TTM BO movement and returns a `struct radeon_fence`.
- Core data structures are `struct radeon_device`, `struct radeon_ring`, `struct radeon_fence`, `struct radeon_ib`, `struct radeon_semaphore`, and `struct radeon_sync`.

## Control Flow

Resume programs semaphore timers, ring size, endian swap bits, read/write pointers, writeback address registers, ring base, IB enable bits, DMA control bits, and RV770+ mode. It then enables the ring, marks it ready, and runs `radeon_ring_test()`. If the DMA ring is also the ASIC copy ring, visible VRAM is expanded to real VRAM only after the test succeeds.

Stop disables `DMA_RB_ENABLE`, marks the DMA ring not ready, and shrinks active VRAM size back to visible VRAM when the DMA copy path depends on this ring. Finalization stops the engine and frees the ring storage.

Ring and IB tests write `0xDEADBEEF` through DMA to a writeback slot, then wait for either polling success or a scheduled IB fence. Failures are reported through DRM errors and return `-EINVAL`, `-ETIMEDOUT`, or lower-level errors.

IB execution optionally writes a future read pointer to writeback memory, pads the ring with NOPs until the indirect-buffer packet lands at the hardware-required 8-DW alignment, then emits the IB GPU address and length/high-address field.

`r600_copy_dma()` creates sync state, computes dword copy size from GPU pages, splits copies into chunks up to `0xFFFE` dwords, locks ring space, syncs against the reservation object, emits `DMA_PACKET_COPY` packets, emits a fence, commits the ring, and attaches sync cleanup to the fence. Error paths undo the ring lock or free sync state.

## Dependencies

The file includes `radeon.h`, `radeon_asic.h`, `r600.h`, and `r600d.h`. It depends on register access macros (`RREG32`, `WREG32`), DMA packet macros, Radeon ring helpers, fence helpers, IB allocation/scheduling helpers, writeback memory offsets, reset/lockup helpers (`r600_gpu_check_soft_reset()`, `radeon_ring_test_lockup()`), sync helpers, and `radeon_ttm_set_active_vram_size()`.

## Integration Points

The functions are used as DMA ring callbacks in the Radeon ASIC table. `r600_copy_dma()` integrates with TTM buffer-object moves through the ASIC copy callback and the selected DMA ring index. Fence and semaphore emission integrate with cross-ring synchronization, interrupt delivery, and the common Radeon scheduler/IB path. Ring pointer callbacks integrate with writeback memory when `rdev->wb.enabled` is true, otherwise they read hardware registers directly.

## Risks

DMA ring setup is sensitive to register bitfields, endian swap bits, writeback addresses, and ring-size encoding. IB packet alignment is a known hardware requirement; wrong padding can cause command execution failure. Copy chunking and address masking must preserve low/high GPU address bits and avoid exceeding packet count limits. Error paths must not leave a locked ring or leaked sync object. Lockup detection depends on soft-reset masks, so a stale reset signal can produce false positives or missed hangs.

## Test/Build Signals

Build signals include successful compilation with DMA register and packet definitions. Runtime signals include `r600_dma_ring_test()` and `r600_dma_ib_test()` logging success, DMA fences interrupting and completing, semaphores synchronizing with other rings, TTM BO moves completing through `r600_copy_dma()`, and no DMA reset bit appearing under normal copy load. Timeout or unexpected writeback values indicate ring setup, packet emission, or fence synchronization regressions.
