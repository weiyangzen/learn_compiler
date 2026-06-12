# Research: sources/linux/drivers/accel/ivpu/ivpu_job.h

## Purpose
`ivpu_job.h` declares the public job-management surface used by the rest of the IVPU driver. It defines the host representations of command queues and jobs and exposes the submission, abort, and completion-management entrypoints implemented in `ivpu_job.c`.

## Important APIs/data structures
- `struct ivpu_cmdq` packages queue memory (`mem`), firmware-visible queue pointer (`jobq`), preemption buffers, doorbell ID, priority, and whether the queue is legacy.
- `struct ivpu_job` captures submitter context, completion fence, command buffer VPU address, job/queue IDs, engine index, firmware status, optional preemption buffers, and the flex-array of BO references.
- Declared IOCTL entrypoints: `ivpu_submit_ioctl()`, `ivpu_cmdq_create_ioctl()`, `ivpu_cmdq_destroy_ioctl()`, `ivpu_cmdq_submit_ioctl()`.
- Declared coordination hooks: `ivpu_context_abort_locked()`, `ivpu_cmdq_release_all_locked()`, `ivpu_cmdq_reset_all_contexts()`, `ivpu_cmdq_abort_all_jobs()`, `ivpu_job_done_consumer_init()`, `ivpu_job_done_consumer_fini()`, `ivpu_job_handle_engine_error()`, `ivpu_context_abort_work_fn()`, `ivpu_jobs_abort_all()`.

## Control flow
- The header itself has no executable flow; its role is to define the control points other modules call.
- `ivpu_pm.c` and MMU fault handling use the abort/reset APIs to tear down jobs and queues during recovery.
- DRM ioctl dispatch routes user submission calls into the declared IOCTL handlers.
- IPC setup/teardown uses the declared job-done consumer helpers to subscribe to firmware completion traffic.

## Dependencies
- Includes `linux/kref.h` and `linux/idr.h` for lifecycle and ID management support used by the implementation.
- Includes `ivpu_gem.h`, reflecting that job objects directly retain `struct ivpu_bo` pointers.
- Depends on forward-declared `struct ivpu_device` and `struct ivpu_file_priv`, tying job objects to device-global and per-file state.

## Integration points
- Other IVPU modules include this header to submit work, release queues on file close, and respond to recovery events.
- Trace code includes it so tracepoints can inspect job metadata.
- The flexible-array `bos[]` shape makes this struct the bridge between DRM GEM objects and firmware job-queue entries.

## Risks
- The layout of `struct ivpu_job` is part of many internal call chains; adding fields carelessly can break allocation sizing via `kzalloc_flex()`.
- `struct ivpu_cmdq` mixes user-visible IDs and firmware-visible doorbell IDs. Confusing them would corrupt queue teardown and restart logic.
- Consumers must respect locking expectations implied by names like `*_locked`; the header does not enforce that contract.

## Test/build signals
- Build signal: every consumer of job submission or abort logic depends on this header compiling cleanly with forward declarations only.
- Validation signals are mostly behavioral: queue allocation, fence completion, abort-on-recovery, and correct propagation of `job_status` to BO state.
