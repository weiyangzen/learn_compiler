# Research: sources/linux/drivers/md/dm-vdo/flush.c

## Purpose
`flush.c` implements VDO flush request coordination. It groups block-layer flush/FUA bios into `vdo_flush` requests, advances VDO flush generations through logical zones and the packer, waits until older logical work is inactive, then submits the collected flush bios to the backing device.

## Important APIs/Data Structures
- Private `struct flusher` owns admin state, generation counters, notifier/pending queues, a mempool of `struct vdo_flush`, waiting bios, a spinlock, and bio-thread rotation state.
- `struct vdo_flush` is declared in `flush.h` and carries a completion, bio list, wait-queue entry, and generation number.
- Public APIs: `vdo_make_flusher()`, `vdo_free_flusher()`, `vdo_get_flusher_thread_id()`, `vdo_launch_flush()`, `vdo_complete_flushes()`, `vdo_dump_flusher()`, `vdo_drain_flusher()`, and `vdo_resume_flusher()`.

## Control Flow
`vdo_launch_flush()` records an incoming bio under the flusher lock and, if a flush object is available, moves all waiting bios into that flush and enqueues a completion on the packer/flusher thread. `flush_vdo()` assigns a generation, queues the flush for notification, and starts notification if no earlier notifier is active. Notification walks logical zones via `increment_generation()`, then calls `flush_packer_callback()`, then `finish_notification()` moves the flush to the pending queue. `vdo_complete_flushes()` compares pending flush generations against every logical zone's `oldest_active_generation`; safe flushes are completed by `vdo_complete_flush()`, which queues `vdo_complete_flush_callback()` on a selected bio queue. Completion submits bios to the backing device and recycles or frees the flush object.

## Dependencies
The file uses Linux mempool, spinlock, and bio list facilities. Local dependencies include logging, allocation, assertions, admin-state management, completions, IO submission, logical zones, slab depot, VDO core types, and thread configuration.

## Integration Points
The flusher is owned by `struct vdo`, uses the packer thread for generation assignment and notification, calls into logical zones to publish flush generations, calls the packer to increment its flush generation, and submits final bios to configured bio threads. Drain/resume integrate with the VDO admin-state machinery.

## Risks
- Correctness depends on all state transitions that touch `struct flusher` running on the flusher thread except fields protected by `lock`.
- Allocation failure is intentionally deferred by leaving bios in `waiting_flush_bios`; release/reuse logic must remain correct to prevent stuck flush bios.
- Generation comparisons against `oldest_active_generation` must remain monotonic or flushes can complete too early.
- Drain completion depends on both pending flushes and waiting bios being empty.

## Test/Build Signals
Signals include tests or traces for empty flush bio handling, FUA-triggered flush grouping, mempool allocation failure/retry, multi-logical-zone notification ordering, bio-thread rotation, drain/resume behavior, and read-only transition on invalid admin state. Build signals include successful use of VDO completion types and no missing local dependencies.
