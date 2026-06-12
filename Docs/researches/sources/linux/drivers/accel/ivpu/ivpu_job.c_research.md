# Research: sources/linux/drivers/accel/ivpu/ivpu_job.c

## Purpose
`ivpu_job.c` is the IVPU job submission and completion path. It owns command queue lifecycle, converts DRM IOCTL submissions into firmware-visible `vpu_job_queue` entries, tracks in-flight jobs, and resolves completion, timeout, abort, and engine-reset cases.

## Important APIs/data structures
- `struct ivpu_cmdq` and `struct ivpu_job` from `ivpu_job.h` are the core host-side queue and job objects.
- IOCTL entrypoints: `ivpu_submit_ioctl()`, `ivpu_cmdq_submit_ioctl()`, `ivpu_cmdq_create_ioctl()`, `ivpu_cmdq_destroy_ioctl()`.
- Completion infrastructure uses a private `struct ivpu_fence` layered on `dma_fence`.
- In-flight jobs are indexed in `vdev->submitted_jobs_xa`; per-context command queues live in `file_priv->cmdq_xa`.
- Firmware-visible queue layout comes from `struct vpu_job_queue`, `struct vpu_job_queue_header`, and `struct vpu_job_queue_entry` in `vpu_jsm_api.h`.

## Control flow
- Submission starts in the IOCTL validators, which reject unsupported engines, bad priorities, invalid buffer counts, misaligned command offsets, uninitialized contexts, and MMU-faulted contexts.
- `ivpu_submit()` copies user buffer handles, creates an `ivpu_job`, binds referenced BOs, validates the command buffer and optional preemption buffer, and adds fences to the GEM reservation objects.
- `ivpu_job_submit()` runtime-resumes the device, acquires or creates a command queue, registers its doorbell with firmware, initializes preemption buffers if needed, assigns a job ID, pushes a queue entry, rings the hardware doorbell, and arms timeout detection.
- Completion arrives through `ivpu_job_done_callback()` on `VPU_IPC_CHAN_JOB_RET`. Normal completions call `ivpu_job_signal_and_destroy()`. Engine-reset-required statuses call `ivpu_job_handle_engine_error()`, which marks the context faulty and defers cleanup to `context_abort_work`.
- Recovery-side cleanup uses `ivpu_jobs_abort_all()`, `ivpu_cmdq_abort_all_jobs()`, `ivpu_context_abort_locked()`, and `ivpu_context_abort_work_fn()` to unregister doorbells, release contexts, discard MMU events, resume HW scheduling if possible, and abort stuck jobs.

## Dependencies
- Power/runtime PM: `ivpu_rpm_get()`, `ivpu_rpm_put()`, timeout helpers from `ivpu_pm.h`.
- Firmware/JSM messaging: doorbell registration, context release, engine reset, resume-engine calls from `ivpu_jsm_msg.h`.
- MMU fault coordination: `ivpu_mmu_disable_ssid_events()` and `ivpu_mmu_discard_events()`.
- IPC completion registration: `ivpu_ipc_consumer_add()` and `ivpu_ipc_consumer_del()`.
- GEM/DRM reservation and BO management: `drm_gem_object_lookup()`, `ivpu_bo_bind()`, reservation locking, and fence attachment.

## Integration points
- User space reaches this file through DRM IVPU submission and command-queue-management ioctls defined in UAPI.
- Firmware consumes the queue memory allocated here and signals completion with JSM `JOB_DONE` payloads.
- PM code relies on the submitted-job xarray and timeout helpers here to detect hangs and gate autosuspend.
- Tracepoints emit `trace_job("create"|"submit"|"done", job)` for observability.

## Risks
- Locking is cross-cutting: submission paths hold both `submitted_jobs_lock` and `file_priv->lock`, while abort/recovery paths traverse global context state. Ordering mistakes would deadlock or leak jobs.
- Queue bookkeeping is stateful across firmware resets. `ivpu_cmdq_reset_all_contexts()` only clears local doorbell state and depends on later lazy re-registration.
- Job completion semantics depend on MMU fault state. A job that finished successfully can still be surfaced as aborted when its context faulted concurrently.
- Preemption buffer handling has both user-provided and kernel-allocated modes; mismatched size or mapping attributes fail submission.

## Test/build signals
- Build signal: this file is compiled as part of the IVPU DRM accelerator driver and depends on DRM fence/reservation, IPC, and PM symbols.
- Behavioral signals include debug categories `JOB` and `IOCTL`, job tracepoints, runtime-PM transitions, and timeout-driven abort/recovery paths.
- Useful validation targets are: legacy queue submit, managed command queue create/submit/destroy, firmware completion handling, MMU-fault-induced aborts, and null-hardware/null-submission test modes.
