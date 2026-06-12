# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_job.c

## Purpose
This file implements Panfrost job-manager scheduling, hardware job submission, custom fences, job interrupt handling, timeout recovery, GPU reset orchestration, per-file job contexts, and scheduler entity priority handling.

## Important APIs/Data Structures
Important structures include internal `struct panfrost_queue_state`, `struct panfrost_job_slot`, and `struct panfrost_fence`, plus public `struct panfrost_job` and `struct panfrost_jm_ctx` from the header. It defines three engine names for fragment, vertex-tiler, and compute-only slots. Key APIs include `drm_sched_init()`, `drm_sched_entity_init()`, `drm_sched_job_arm()`, `drm_sched_entity_push_job()`, `dma_fence_init()`, `panfrost_mmu_as_get/put()`, `panfrost_devfreq_record_busy/idle()`, and job-manager register programming through `job_write()`.

## Control Flow
Userspace submission reaches `panfrost_job_push()` after ioctl setup. The function locks BO reservations, arms the scheduler job, collects implicit dependencies, pushes it to the selected scheduler entity, and attaches the render-done fence to all BOs. The scheduler calls `panfrost_job_run()`, which creates a hardware completion fence and calls `panfrost_job_hw_submit()`. Hardware submission resumes runtime PM, obtains an address-space assignment, records devfreq busy, writes job head, affinity, config, optional flush ID, queues the job in one of two hardware subslots, and starts the slot. IRQ handling masks interrupts in the hard IRQ, processes completions/errors in the thread, signals fences, handles stopped/terminated/faulted jobs, requeues eligible second-slot jobs, and balances MMU/devfreq/runtime PM state. Timeout handling dumps state, marks reset pending, stops schedulers, soft-stops jobs, drains interrupts, resets hardware, resubmits jobs, restarts schedulers, and reenables interrupts.

## Dependencies
The file depends on DRM GPU scheduler, dma-fence, dma-resv, runtime PM, interrupts, MMIO polling, Panfrost device/devfreq/features/issues/GEM/register/GPU/MMU/dump headers, and the Panfrost uAPI definitions.

## Integration Points
`panfrost_drv.c` creates and destroys job contexts and constructs jobs for submission. `panfrost_device.c` initializes/finalizes and resets the job manager. `panfrost_mmu.c` provides address-space assignment. `panfrost_gpu.c` provides cycle counters and reset/power behavior. `panfrost_dump.c` is invoked on timeout. fdinfo profiling uses per-file engine usage updated here.

## Risks
This is a high-concurrency file: scheduler threads, IRQ threads, reset work, runtime PM, MMU address-space lifetime, BO reservations, and job-context destruction all interact. Fence signaling and job cleanup must keep references balanced. Reset handling manually corrects runtime PM/devfreq/cycle-counter state for stuck jobs. Hardware with no job-chain disambiguation uses a lower credit limit to avoid stopping the wrong subslot. High-priority contexts require capability or DRM master checks.

## Test/Build Signals
Build signals include successful linkage with DRM scheduler and all Panfrost subsystems. Runtime signals include job submission/completion fences signaling, BO reservation fences appearing, job timeout reset recovery, context create/destroy including in-flight cancellation, no PM/devfreq count imbalance after reset, no lockdep warnings around scheduler/reset paths, and fdinfo engine usage updating when profiling is enabled.
