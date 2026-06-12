# Research: sources/linux/drivers/gpu/drm/radeon/radeon_semaphore.c

## Purpose
- Provides Radeon GPU semaphore objects used for cross-ring synchronization.
- Allocates small GPU-visible semaphore memory, emits ASIC-specific wait/signal packets, and releases semaphore storage after the associated fence.
- Adds tracepoints and ring debug metadata for semaphore operations.

## Important APIs/Data Structures
- `radeon_semaphore_create()` allocates `struct radeon_semaphore` and an 8-byte suballocation from `rdev->ring_tmp_bo`.
- `radeon_semaphore_emit_signal()` and `radeon_semaphore_emit_wait()` call `radeon_semaphore_ring_emit()` with signal/wait direction.
- `radeon_semaphore_free()` checks `waiters`, frees the suballocation with an optional fence, and releases the object.
- `struct radeon_semaphore` carries `sa_bo`, `gpu_addr`, and signed `waiters`.

## Control Flow
- Creation allocates kernel memory, allocates aligned GPU storage, records the GPU address, initializes wait count to zero, and writes a zero initial semaphore value through the mapped suballocation.
- Signal emission traces the operation, calls the ring backend, decrements `waiters` on success, and records the last signal address in the ring.
- Wait emission traces the operation, calls the ring backend, increments `waiters` on success, and records the last wait address in the ring.
- Free warns if waits exceed signals, then defers or immediately frees the suballocated storage depending on the supplied fence.

## Dependencies
- Depends on `radeon.h` for semaphore structs, suballocator helpers, ring state, and ASIC semaphore emission callback.
- Depends on `radeon_trace.h` for `radeon_semaphore_signale` and `radeon_semaphore_wait` tracepoints.
- Uses the ring temporary SA manager initialized elsewhere.

## Integration Points
- `radeon_sync_rings()` creates semaphores, emits signals on producer rings, and emits waits on the target ring.
- UVD/VCE/GFX/DMA ASIC code supplies the actual packet encoding through `radeon_semaphore_ring_emit()`.
- Ring debugfs reports `last_semaphore_signal_addr` and `last_semaphore_wait_addr` set here.

## Risks
- The `waiters` accounting is a lockup diagnostic, not a hardware guarantee; failed emission paths must preserve balance.
- If semaphore storage is freed without an adequate fence, later GPU waits can reference recycled memory.
- Failure after semaphore creation but before `radeon_sync_free()` can leak or warn unless callers unwind all stored semaphores.
- Tracepoint name `radeon_semaphore_signale` contains the spelling used by the ABI and must remain consistent with `radeon_trace.h`.

## Test/Build Signals
- Build checks semaphore tracepoint declarations and backend emit prototypes.
- Runtime signals include ring sync tests, no "hardware lockup imminent" warnings, and correct debugfs last semaphore addresses during hangs.
