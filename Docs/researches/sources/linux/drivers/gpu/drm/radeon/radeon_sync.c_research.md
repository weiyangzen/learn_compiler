# Research: sources/linux/drivers/gpu/drm/radeon/radeon_sync.c

## Purpose
- Aggregates fences that a Radeon command submission must wait for and emits cross-ring synchronization.
- Uses GPU semaphores when possible and CPU fence waits as a fallback.
- Tracks the latest VM update fence separately for VM flush decisions.

## Important APIs/Data Structures
- `radeon_sync_create()` initializes `struct radeon_sync` arrays.
- `radeon_sync_fence()` records the latest fence per ring and the latest VM update fence.
- `radeon_sync_resv()` imports relevant fences from a `dma_resv`.
- `radeon_sync_rings()` emits producer-ring semaphore signals and target-ring waits.
- `radeon_sync_free()` releases all semaphores with an optional fence.
- `struct radeon_sync` uses `semaphores[RADEON_NUM_SYNCS]`, `sync_to[RADEON_NUM_RINGS]`, and `last_vm_update`.

## Control Flow
- Fence collection keeps only the later fence for each ring, reducing redundant waits.
- Reservation synchronization iterates DMA fences, converts same-device Radeon fences to GPU syncs, and CPU-waits foreign fences.
- Ring synchronization skips fences that do not need sync to the target ring, rejects disabled producer rings, creates a semaphore, allocates signal-ring space, emits signal and wait packets, commits the signal ring, and marks the fence as synced to the target.
- If there are more dependencies than `RADEON_NUM_SYNCS`, or semaphore emission is unsupported, it falls back to `radeon_fence_wait()`.

## Dependencies
- Depends on `radeon.h` for fences, rings, semaphores, and ring allocation.
- Depends on Linux DMA reservation iteration and DMA fence wait APIs.
- Depends on `radeon_trace.h` indirectly through semaphore functions.

## Integration Points
- Command submission and VM page-table updates use this object to synchronize BO reservations and VM updates.
- `radeon_ib` embeds sync state consumed by IB scheduling paths outside this file.
- `last_vm_update` feeds `radeon_vm_flush()` decisions so VMID flushes wait for page table updates.

## Risks
- Caller must already have reserved enough space on the waiter ring; this file explicitly assumes that before emitting wait packets.
- Returning early after some semaphores are created relies on later `radeon_sync_free()` cleanup.
- CPU fallback waits can hurt latency and can sleep in paths that must allow it.
- Syncing to a disabled ring is rejected to avoid GPU deadlocks, so ring readiness must be accurate.

## Test/Build Signals
- Build validates DMA reservation API usage and Radeon fence conversion helpers.
- Runtime signals include `radeon_test_syncing()`, clean cross-ring fence ordering, absence of disabled-ring sync errors, and no leaked semaphore warnings.
