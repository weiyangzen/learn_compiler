# Research: sources/linux/drivers/gpu/drm/drm_vblank_work.c

## Purpose
This file implements `drm_vblank_work`, a delayed work mechanism that runs work after a target vblank using a real-time-priority kthread worker. It supports time-sensitive display programming that should happen soon after a vblank but cannot safely execute in hard IRQ context.

## Important APIs/Data Structures
Exported APIs include `drm_vblank_work_schedule`, `drm_vblank_work_cancel_sync`, `drm_vblank_work_flush`, `drm_vblank_work_flush_all`, and `drm_vblank_work_init`. Internal integration functions are `drm_handle_vblank_works`, `drm_vblank_cancel_pending_works`, `drm_vblank_worker_init`, `drm_vblank_flush_worker`, and `drm_vblank_destroy_worker`. State lives in `struct drm_vblank_work`, `struct drm_vblank_crtc.pending_work`, `work_wait_queue`, and a per-CRTC `kthread_worker`.

## Control Flow
Scheduling takes `event_lock`, rejects work during cancellation or modeset, obtains a vblank reference for newly pending work, records the target count, and either queues the kthread work immediately if the target passed and `nextonmiss` is false or links it into the CRTC pending list. `drm_handle_vblank_works` runs under `event_lock` after count updates, moves all due work to the kthread worker, drops each vblank reference, and wakes flush waiters. Cancellation removes pending list entries, drops references, blocks self-rearming through `cancelling`, and waits for running kthread work. Flush waits for list removal and then flushes kthread execution.

## Dependencies
The code depends on core vblank reference management, `drm_vblank_passed`, CRTC/event locking, Linux kthread workers, FIFO scheduling, and wait queues.

## Integration Points
`drm_vblank_init` calls `drm_vblank_worker_init`. `drm_handle_vblank` calls `drm_handle_vblank_works` after event handling. `drm_crtc_vblank_off` calls cancel/flush helpers so pending work cannot survive CRTC shutdown.

## Risks
The mechanism improves scheduling priority but cannot guarantee real-time deadlines on a normal kernel. The pending-list path relies on strict `event_lock` ownership and balanced vblank references. Self-rearming work must respect cancellation state or it can race teardown. Work scheduled while a CRTC is in modeset is intentionally ignored.

## Test/Build Signals
Build signals include kthread worker and DRM vblank symbols. Runtime signals include due work executing once target counts pass, `flush` waiting for pending and running work, warnings when disabling a CRTC with pending work, and no leaked vblank references after cancellation.
