# Research: sources/linux/drivers/gpu/drm/radeon/radeon_fence.c

## Purpose
`radeon_fence.c` implements Radeon GPU/CPU synchronization through DMA fences. It emits fence commands on GPU rings, tracks sequence completion via writeback memory or scratch registers, waits for ring progress, detects lockups, signals DMA fence waiters, coordinates inter-ring synchronization state, initializes per-ring fence drivers, and exposes debugfs fence/reset controls.

## Important APIs and Data Structures
- `radeon_fence_emit()` allocates and initializes a `struct radeon_fence`, assigns a ring sequence number, emits the hardware fence command, and schedules lockup checking.
- `radeon_fence_process()`, `radeon_fence_signaled()`, `radeon_fence_wait_timeout()`, `radeon_fence_wait()`, `radeon_fence_wait_next()`, and `radeon_fence_wait_empty()` are the main completion and wait APIs.
- `radeon_fence_driver_init()`, `radeon_fence_driver_start_ring()`, `radeon_fence_driver_fini()`, and `radeon_fence_driver_force_completion()` manage per-ring driver readiness.
- `radeon_fence_need_sync()` and `radeon_fence_note_sync()` track whether one ring must semaphore-wait on another.
- `radeon_fence_ops` integrates Radeon fences with the kernel `dma_fence` framework.
- Per-ring `struct radeon_fence_driver` fields include `sync_seq[]`, `last_seq`, scratch/writeback addresses, delayed lockup work, and initialization state.

## Control Flow
Fence emission increments the ring's own `sync_seq`, initializes a DMA fence with the device fence context plus ring index, calls hardware ring emission, traces the event, and queues delayed lockup checking. Completion processing reads the current fence value from writeback or scratch, folds 32-bit hardware sequence values into the 64-bit software range, atomically advances `last_seq`, wakes waiters if progress occurred, and keeps lockup checks queued while emitted fences remain.

Waits first poll all target rings, enable software IRQs and trace markers, then sleep on `rdev->fence_queue` until any target sequence signals or `needs_reset` is set. Lockup delayed work obtains the exclusive lock if possible, applies delayed IRQ enables, checks activity, and if no activity is present asks `radeon_ring_is_lockup()`; suspected lockups set `rdev->needs_reset` and wake waiters so higher layers can reset. DMA-fence signaling uses a waitqueue callback that signals locked fences and releases IRQ references.

## Dependencies
The file depends on Linux atomics, wait queues, delayed work, debugfs, firmware sizing for UVD fence placement, scheduler signal state, and DMA fence APIs. Radeon dependencies include ring emission, ring lockup detection, IRQ software interrupt get/put, scratch registers, writeback memory, UVD firmware memory, tracepoints, `exclusive_lock`, and reset handling in `radeon_device.c`.

## Integration Points
GEM waits, page flips, suspend, ring tests, command submission, and BO movement all rely on this fence layer. `radeon_device.c` waits for empty rings during suspend and forces completion during reset/failure. `radeon_display.c` waits on BO fences before page flips and invokes GPU reset on `-EDEADLK`. Debugfs entries expose `radeon_fence_info` and `radeon_gpu_reset`.

## Risks
Sequence handling bridges 32-bit hardware values and 64-bit software counters; wraparound or stale reads can falsely signal or miss fences. IRQ reference accounting must pair gets and puts across normal waits, callbacks, and delayed IRQ paths. Lockup detection can trigger resets while other paths hold or need `exclusive_lock`. Force completion prevents indefinite waits but can hide lost GPU work. UVD uses fence memory behind firmware, so firmware size/alignment must be correct.

## Test and Build Signals
Build should cover `CONFIG_DEBUG_FS` and firmware/UVD-enabled paths. Runtime signals include monotonic `radeon_fence_info`, no stuck waits under GEM/CS workloads, correct `-EDEADLK` propagation on simulated hangs, successful GPU reset through debugfs, clean driver unload after waiting or forcing fence completion, and no leaked software IRQ references after fence waits.
