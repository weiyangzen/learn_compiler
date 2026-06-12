# Research: sources/linux/drivers/gpu/drm/radeon/radeon_ring.c

## Purpose
- Implements Radeon command ring bookkeeping shared by graphics, DMA, UVD, and VCE engines.
- Provides allocation, locking, commit, rollback, backup/restore, initialization, teardown, lockup detection, and debugfs inspection for `struct radeon_ring`.
- Bridges CPU-written ring memory with ASIC-specific read/write-pointer and HDP flush callbacks.

## Important APIs/Data Structures
- `radeon_ring_alloc()`, `radeon_ring_lock()`, `radeon_ring_commit()`, and `radeon_ring_unlock_commit()` are the normal command-emission lifecycle.
- `radeon_ring_undo()` and `radeon_ring_unlock_undo()` restore `wptr` on failed emission.
- `radeon_ring_backup()` and `radeon_ring_restore()` preserve unprocessed ring dwords across reset recovery.
- `radeon_ring_init()` allocates a GTT BO for the ring, pins/maps it, sets pointer masks, and wires writeback read-pointer addresses.
- `struct radeon_ring` fields used heavily here include `ring_obj`, `ring`, `ring_size`, `ptr_mask`, `wptr`, `wptr_old`, `ring_free_dw`, `align_mask`, `nop`, `idx`, and debug semaphore addresses.

## Control Flow
- Callers reserve space by locking `rdev->ring_lock`, computing free dwords from hardware read pointer, aligning the request, and waiting on the next fence until enough room exists.
- Command writers fill `ring->ring` through helpers from surrounding Radeon code, then commit pads to fetch alignment, orders CPU writes with `mb()`, optionally flushes HDP by ring or MMIO path, and finally updates the hardware write pointer.
- Initialization creates the backing BO only once, pins it in GTT, maps CPU access, sets writeback metadata when WB is enabled, and registers debugfs files.
- Backup locks the ring, reads a saved or writeback next read pointer, copies unprocessed dwords into a temporary array, and restore re-emits those dwords through the normal lock/commit path.
- Lockup detection compares the current hardware read pointer with `last_rptr` and reports a stall after `radeon_lockup_timeout` milliseconds.

## Dependencies
- Depends on `radeon.h` for ring helpers, ASIC callback tables, BO helpers, fence helpers, writeback state, and register access macros.
- Uses DRM debugfs and seq-file APIs when `CONFIG_DEBUG_FS` is enabled.
- Relies on ASIC-specific callbacks: `ring[idx]->hdp_flush`, `mmio_hdp_flush`, `radeon_ring_get_rptr()`, `radeon_ring_get_wptr()`, and `radeon_ring_set_wptr()`.

## Integration Points
- Ring allocation and commit are used by fence emission, IB scheduling, semaphore waits/signals, VM updates, copy engines, and media engines.
- `radeon_ring_supports_scratch_reg()` advertises scratch-register support for GFX and Cayman CP rings.
- Debugfs files named by ring index expose live ring pointers, ring contents, and last semaphore addresses for hang diagnosis.
- Reset recovery can pair `radeon_ring_backup()` with `radeon_ring_restore()` to replay pending command streams.

## Risks
- Ring size is assumed to be a power of two; pointer masking and free-space math depend on that invariant.
- Missing or mismatched padding can violate hardware fetch alignment.
- HDP flush ordering is subtle: ring-emitted flushes happen before padding, MMIO flushes after the memory barrier.
- Backup cannot work without a saved read pointer register or writeback, so recovery may silently skip replay on some configurations.
- `radeon_ring_init()` returns early on reserve/pin/map failures; callers must perform higher-level cleanup for partially created BOs.

## Test/Build Signals
- Build coverage validates ASIC callback signatures, ring index constants, and debugfs show helpers.
- Runtime signals include ring tests, successful fence progress, absence of lockup reports, valid debugfs ring dumps, and correct GPU recovery after backup/restore.
