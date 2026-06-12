# Research: sources/linux/drivers/gpu/drm/radeon/si_dma.c

## Purpose

`si_dma.c` implements Southern Islands DMA helper operations for the Radeon driver. It provides DMA lockup detection, VM page-table update command emission, VM TLB flush command emission on DMA rings, and a DMA-backed GPU memory copy path used by buffer-object movement.

## Important APIs and Data Structures

- `si_dma_is_lockup(struct radeon_device *rdev, struct radeon_ring *ring)` checks SI soft-reset status through `si_gpu_check_soft_reset` and then applies Radeon ring lockup tracking/testing for DMA0 or DMA1.
- `si_dma_vm_copy_pages(...)` emits DMA copy packets that copy PTE data from a source GPU/GART address to a page-entry address.
- `si_dma_vm_write_pages(...)` emits DMA write packets containing literal PTE values. It maps system pages through `radeon_vm_map_gart` when `R600_PTE_SYSTEM` is set, writes direct addresses for valid non-system pages, or writes zero for invalid entries, then ORs in PTE flags.
- `si_dma_vm_set_pages(...)` emits `DMA_PTE_PDE_PACKET` commands for physically contiguous pages, using a value, mask, and increment.
- `si_dma_vm_flush(struct radeon_device *rdev, struct radeon_ring *ring, unsigned vm_id, uint64_t pd_addr)` emits DMA SRBM register writes to update a VM page-table base, flush HDP, request VM invalidation, and poll for completion.
- `si_copy_dma(...)` locks the selected DMA copy ring, synchronizes a reservation object, emits chunked DMA copy packets, emits a fence, commits the ring, and returns the fence.

## Control Flow

- Lockup detection computes a reset mask from `si_gpu_check_soft_reset`. DMA ring index selects `RADEON_RESET_DMA` or `RADEON_RESET_DMA1`. If the relevant block is not in the reset mask, the ring lockup state is refreshed and the function returns false; otherwise `radeon_ring_test_lockup` decides whether the stalled ring is real.
- VM copy/write/set helpers all loop until `count` PTEs are covered. Each chunk is capped to hardware packet limits: copy uses byte chunks up to `0xFFFF8`, write/set use dword counts up to `0xFFFFE`.
- `si_dma_vm_flush` writes the page-directory base to either the context0-7 register range or context8-15 register range based on `vm_id`, then emits cache flush, invalidate request, and poll packets.
- `si_copy_dma` computes bytes from GPU pages, divides the operation into chunks of at most `0xFFFFF` bytes, reserves enough ring space for all packets plus fence overhead, syncs external reservations into the ring, emits packetized copies, emits a fence, and either undoes or commits the ring lock depending on fence emission success.

## Dependencies

- Includes are `radeon.h`, `radeon_asic.h`, `radeon_trace.h`, `si.h`, and `sid.h`.
- The file depends on SI DMA packet macros such as `DMA_PACKET`, `DMA_PACKET_COPY`, `DMA_PACKET_WRITE`, `DMA_PACKET_SRBM_WRITE`, `DMA_PACKET_POLL_REG_MEM`, `DMA_PACKET_NOP`, and `DMA_PTE_PDE_PACKET`.
- It uses VM and PTE definitions such as `R600_PTE_SYSTEM`, `R600_PTE_VALID`, `VM_CONTEXT0_PAGE_TABLE_BASE_ADDR`, `VM_CONTEXT8_PAGE_TABLE_BASE_ADDR`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, and `VM_INVALIDATE_REQUEST`.
- It relies on common Radeon ring, sync, reservation, and fence helpers: `radeon_ring_lock`, `radeon_ring_write`, `radeon_ring_unlock_undo`, `radeon_ring_unlock_commit`, `radeon_sync_create`, `radeon_sync_resv`, `radeon_sync_rings`, `radeon_sync_free`, and `radeon_fence_emit`.
- The SI-specific reset dependency is the `si_gpu_check_soft_reset` prototype from `si.h`.

## Integration Points

- DMA lockup detection plugs into the Radeon ring health path for `R600_RING_TYPE_DMA_INDEX` and `CAYMAN_RING_TYPE_DMA1_INDEX`.
- VM page-table helpers are used by Radeon VM update paths when page tables are updated through SI DMA rings rather than CP packets.
- `si_dma_vm_flush` is the DMA-ring equivalent of the CP-side VM flush in `si.c`; both update VM page-directory base registers, flush HDP, and invalidate VM contexts.
- `si_copy_dma` is registered through the ASIC copy callback path and used by TTM/Radeon memory management to move GPU pages using DMA.

## Risks

- Packet size limits are hardware-specific. Incorrect chunking would overflow packet fields or leave part of a page-table/copy operation undone.
- Address high bits are masked to `0xff` in DMA packets. This must match SI DMA address field width.
- `si_dma_vm_flush` assumes `vm_id` maps cleanly to contexts 0-15. A caller passing an out-of-range VM ID would create an invalid invalidate bit and register selection.
- PTE writes depend on flags being consistent with the address type. Setting `R600_PTE_SYSTEM` changes address translation through `radeon_vm_map_gart`.
- `si_copy_dma` must reserve the correct ring dword count. Under-reservation would corrupt ring emission; over-reservation only wastes space.
- Fence emission failure is handled by undoing the ring lock, but callers must correctly handle `ERR_PTR` returns.

## Test and Build Signals

- Build signals include successful resolution of SI DMA packet macros, VM register macros, Radeon ring/fence/sync helpers, and `si_gpu_check_soft_reset`.
- Runtime success signals include DMA ring tests passing, BO moves completing with returned fences, VM page updates producing valid mappings, and VM invalidations completing without timeout.
- Error signals include `radeon: moving bo (...)` from ring-lock failure, fence emission errors returned as `ERR_PTR`, DMA ring lockup detection, GPU reset masks including DMA/DMA1, and VM faults after page-table update or flush operations.
- Useful hardware tests include VRAM-to-VRAM and GTT-to-VRAM BO moves, VM map/unmap stress, DMA0 and DMA1 fence processing, DMA lockup recovery, and suspend/resume after DMA VM activity.
