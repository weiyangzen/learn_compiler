# Research: sources/linux/drivers/gpu/drm/radeon/rv770_dma.c

## Purpose
This file implements RV770-family GPU memory copies through the DMA ring. It is used by Radeon TTM buffer movement when the ASIC copy callback selects the DMA engine.

## Important APIs/Data Structures
The sole exported function is `rv770_copy_dma`. It uses `struct radeon_device`, `struct radeon_ring`, `struct radeon_sync`, `struct radeon_fence`, and an optional `struct dma_resv` reservation object. DMA command packets are emitted with `DMA_PACKET(DMA_PACKET_COPY, ...)`.

## Control Flow
The function creates a sync object, computes the transfer size in dwords from GPU pages, splits the copy into chunks of at most `0xFFFF` dwords, locks enough DMA ring space, syncs against the reservation object and other rings, emits one five-dword DMA copy packet per chunk, emits a fence, commits the ring, frees sync state, and returns the fence. Ring-lock or fence-emission failures unwind with `ERR_PTR`.

## Dependencies
The file depends on Radeon core types and ring/sync/fence helpers from `radeon.h`, ASIC ring selection from `radeon_asic.h`, and DMA packet/register definitions from `rv770d.h`.

## Integration Points
The function integrates with the ASIC copy callback through `rdev->asic->copy.dma_ring_index`, TTM buffer migration via GPU page offsets, reservation synchronization through `radeon_sync_resv`, and Radeon fence tracking for asynchronous completion.

## Risks
Offsets are masked with `0xfffffffc`, so callers must provide appropriately aligned GPU addresses. The ring-space calculation assumes five dwords per loop plus eight extra dwords; any packet format change would require adjustment. Large transfers rely on correct chunking and address incrementing. Sync errors are not assigned to `r` in this function after `radeon_sync_resv/rings`, so behavior depends on those helpers' side effects in this codebase.

## Test/Build Signals
Build validation is straightforward compilation with DMA packet macros. Runtime signals include successful BO moves using the DMA ring, emitted fences completing, no ring lock failures under memory pressure, and correct data after copies that cross the `0xFFFF` dword chunk boundary.
