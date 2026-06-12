# Research: sources/linux/drivers/gpu/drm/xe/xe_gpu_scheduler.c

## Purpose
`xe_gpu_scheduler.c` wraps the DRM GPU scheduler with Xe-specific in-band backend message processing. It lets backends queue control messages onto the scheduler submit workqueue while respecting scheduler stopped state.

## Important APIs/data structures
Public APIs are `xe_sched_init()`, `xe_sched_fini()`, `xe_sched_submission_start()`, `xe_sched_submission_stop()`, `xe_sched_submission_resume_tdr()`, `xe_sched_add_msg()`, `xe_sched_add_msg_locked()`, and `xe_sched_add_msg_head()`. It operates on `struct xe_gpu_scheduler` and `struct xe_sched_msg`.

## Control flow
Initialization fills DRM scheduler init args, stores Xe backend ops, initializes the message lock/list/work, and calls `drm_sched_init()`. Adding a message appends or prepends it under `msg_lock` and queues `work_process_msg` if the scheduler is not stopped. The work item exits if stopped, pops one message, calls backend `process_msg()`, then requeues itself if more messages remain. Stop halts the DRM scheduler workqueue and cancels message work synchronously; start restarts it and queues message processing.

## Dependencies
The file depends on DRM GPU scheduler APIs and the Xe scheduler types. Backend implementations provide DRM scheduler backend ops and Xe `process_msg` ops.

## Integration points
GuC or other submission backends can embed `struct xe_gpu_scheduler`, initialize it with backend callbacks, and use messages for operations that must be serialized with submission work.

## Risks
Backend `process_msg()` is responsible for freeing dynamically allocated messages. Calling locked add helpers without holding `msg_lock` violates lockdep assertions. Stopped schedulers defer message processing until restarted.

## Test/build signals
Build signals include DRM scheduler API compatibility. Runtime signals are ordered message processing, no work after stop/cancel, and resumed timeout detection through `xe_sched_submission_resume_tdr()`.
