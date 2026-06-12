# Research: sources/linux/drivers/gpu/drm/imagination/pvr_queue.c

## Purpose

This file implements PowerVR per-context job queues on top of `drm_gpu_scheduler`. It allocates queue firmware state, CCCB command buffers, timeline UFOs, scheduler entities, internal fences, job submission, paired geometry/fragment handling, queue event processing, timeout recovery, and device reset integration.

## Important APIs/Data Structures

- Public queue APIs include `pvr_queue_job_init()`, `pvr_queue_job_arm()`, `pvr_queue_job_push()`, `pvr_queue_job_cleanup()`, `pvr_queue_create()`, `pvr_queue_kill()`, `pvr_queue_destroy()`, `pvr_queue_process()`, `pvr_queue_device_pre_reset()`, `pvr_queue_device_post_reset()`, `pvr_queue_device_init()`, and `pvr_queue_device_fini()`.
- `pvr_queue_sched_ops` provides DRM scheduler callbacks: `prepare_job`, `run_job`, `timedout_job`, and `free_job`.
- Queue fences use `struct pvr_queue_fence`, `pvr_queue_job_fence_ops`, and `pvr_queue_cccb_fence_ops`. Job fences are backed by firmware UFO timeline values; CCCB fences unblock scheduler work when command-buffer space becomes available.
- `struct pvr_queue` owns a scheduler, entity, queue type, context pointer, active/idle list node, in-flight count, CCCB fence context, job fence context, timeline UFO firmware object, last scheduled fence, CCCB, register-state firmware object, context offset, and callstack address.
- Firmware context setup writes `struct rogue_fwif_fwcommoncontext` fields including CCCB addresses, DM type, priority, deadline, PID, context ID, firmware memory context address, and register-state address.

## Control Flow

- Device queue initialization creates active and idle queue lists, initializes a managed mutex, and allocates the shared `powervr-sched` workqueue.
- `pvr_queue_create()` validates the requested queue type against the context type, computes firmware register-state size, allocates CCCB and firmware objects, initializes the firmware context region, creates a timeline UFO, starts the DRM scheduler/entity, and links the queue into the device idle list.
- `pvr_queue_job_init()` rejects faulty contexts, finds the queue for the job type, verifies the command sequence can fit in the CCCB, initializes the DRM scheduler job, and preallocates CCCB, KCCB, and done fences so later arm/push paths do not fail from allocation.
- `pvr_queue_prepare_job()` initializes the done fence, returns internal dependencies for CCCB space or KCCB slot reservation, and finally handles paired fragment dependencies for combined geometry/fragment submissions.
- `pvr_queue_run_job()` takes PM references, writes native UFO waits, the job command, and UFO update commands into the CCCB, then sends either a normal KCCB kick or a combined geometry/fragment kick.
- Firmware events call `pvr_queue_process()` under the device queue lock. It checks whether CCCB waiters now fit, signals done fences whose sequence number is reached by the timeline UFO, releases PM refs, updates in-flight counts, and moves queues between active and idle lists.
- Timeout and reset paths stop schedulers, reassign parent fences where needed, mark faulty contexts for unfinished jobs, and restart queues after hard reset.

## Dependencies

- Internal driver dependencies include `pvr_cccb.h`, `pvr_context.h`, `pvr_device.h`, `pvr_drv.h`, `pvr_job.h`, `pvr_queue.h`, `pvr_vm.h`, and `pvr_rogue_fwif_client.h`.
- DRM dependencies include `drm_gpu_scheduler`, `drm_sched_entity`, `drm_sched_job`, `drm_sched_fence`, DMA fences, and DRM managed mutex initialization.
- Firmware and command-buffer dependencies include CCCB helpers, KCCB slot reservation/kick helpers, firmware object allocation/mapping, firmware cleanup commands, and Rogue FWIF context/job command structures.
- Kernel dependencies include xarray dependency iteration, lists, atomics, mutexes, spinlocks through fence contexts, workqueues, current task TGID, and module ownership.

## Integration Points

- Context creation uses `pvr_queue_create()` to add geometry/fragment, compute, or transfer queues and to initialize the queue portions of firmware context objects.
- Job submission code initializes, arms, adds dependencies to, and pushes `struct pvr_job` objects through this queue layer.
- Firmware event/IRQ handling is expected to call `pvr_queue_process()` for active queues so completed timeline UFO values become CPU-visible fence signals.
- Power management integrates through PM references in job run/completion, and hard reset integrates through `pvr_queue_device_pre_reset()` and `pvr_queue_device_post_reset()`.
- VM integration appears in firmware context setup through `pvr_vm_get_fw_mem_context()` so each queue points firmware at the correct memory context.

## Risks

- Fence lifetime is subtle: `pvr_queue_fence_release()` defers final context put and fence free to `sched_wq`, so queue/context teardown must tolerate delayed fence release work.
- CCCB capacity depends on remaining native dependency count. Incorrect accounting can either overblock jobs or write too many commands into the client command buffer.
- Paired geometry/fragment submission has special ordering and partial-render fence behavior; mismatched contexts, HWRTs, or queue state are rejected with warnings but could otherwise corrupt scheduling order.
- Timeout handling contains a FIXME and mostly stops/starts the scheduler while reassigning parent fences; it does not perform full recovery by itself and relies on other reset/firmware paths.
- Active/idle list membership is protected by `pvr_dev->queues.lock`, but timeout paths temporarily remove a queue from both lists to avoid races with pending-list processing. Maintenance changes must preserve that exclusion.

## Test/Build Signals

- Build signal: all job types must compile against their Rogue FWIF context-state structures and `drm_sched_init()` API version.
- Queue creation tests should cover render, compute, and transfer context type validation, invalid callstack usage, CCCB allocation failure, firmware object failure, scheduler/entity failure, and cleanup unwind.
- Submission tests should verify CCCB and KCCB internal fences, native UFO waits, paired geometry/fragment ordering, timeline UFO updates, PM reference release, and active/idle list transitions.
- Fault tests should exercise CCCB-full blocking and unblocking, job timeout, context faulty marking, queue kill/destroy with in-flight fences, and pre/post reset scheduler stop/start.
