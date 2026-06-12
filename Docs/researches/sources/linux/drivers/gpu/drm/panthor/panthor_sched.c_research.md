# Research: sources/linux/drivers/gpu/drm/panthor/panthor_sched.c

## Purpose

`panthor_sched.c` implements Panthor command-stream scheduling for Mali CSF firmware. It manages userspace-created groups and queues, maps them onto a limited number of firmware CSG slots, emits kernel-mode command stream ringbuffer instructions for submitted jobs, handles firmware events and job completion, processes timeouts/faults/tiler OOM events, maintains fdinfo statistics, and coordinates scheduler state across reset, suspend, resume, and MMU faults.

## Important APIs/Data Structures

- `struct panthor_scheduler`: device scheduler state, including workqueues, tick work, sync and firmware-event work, priority queues, waiting groups, CSG slots, slot counts, runtime PM state, and reset state.
- `struct panthor_group`: a scheduling group bound to a VM, containing queue pointers, core masks, priority, state, fault/timeout flags, firmware suspend buffers, sync objects, fdinfo data, and work items.
- `struct panthor_queue`: a DRM scheduler/entity pair with a CS ringbuffer, firmware queue interface memory, sync-wait state, timeout state, fence context, in-flight job list, and profiling slots.
- `struct panthor_job`: `drm_sched_job` wrapper containing group/queue selection, userspace command stream call info, ringbuffer span, completion fence, and profiling slot.
- Public APIs include group create/destroy/state/pool functions, job create/get/put/update functions, scheduler init/unplug/reset/PM hooks, MMU fault reporting, firmware event reporting, and fdinfo collection.

## Control Flow

Initialization reads firmware global/CSG/CS interface capabilities, clamps CSG slot count to both firmware limits and unique-priority limits, validates MMU AS availability, initializes priority lists and reset state, creates the scheduler and heap-allocation workqueues, and stores scheduler slot counts in `ptdev->csif_info`.

Group creation validates queue/core arguments, gets the target VM, allocates firmware suspend buffers and group sync objects, allocates a per-file group handle, creates each queue, initializes the group as idle, and places it on the idle list or reset-stopped list. Queue creation allocates a CS ringbuffer kernel BO, firmware interface memory, profiling BO, fence context, timeout work, and a one-entity DRM scheduler.

Job creation validates stream address/size alignment and latest-flush bits, gets the group, checks queue validity and group usability, allocates a completion fence for non-empty streams, computes DRM scheduler credits from profiling-enabled instruction count, and initializes the DRM scheduler job.

`queue_run_job()` is the execution path. It resumes the device, initializes the job fence, reserves a profiling slot, prepares a fixed instruction sequence that flushes caches, optionally samples cycles/timestamps, calls the userspace command stream, increments a per-queue sync object, and writes an error barrier. It copies instructions to the queue ringbuffer, advances `insert`, schedules or rings the group, updates `last_fence`, and returns the job's done fence.

The kernel scheduler tick builds a `panthor_sched_tick_ctx`, syncs current firmware state, selects active and runnable groups by priority/round-robin while respecting CSG and AS slot limits, suspends/terminates evicted groups, starts/resumes selected groups, updates runtime PM/devfreq state, and schedules the next tick when rotation is still needed. RT groups can force immediate preemption.

Firmware events are collected with `panthor_sched_report_fw_events()` and processed on `fw_events_work`. CSG/CS events update idle state, process fatal/fault/tiler-OOM events, queue sync update work, and ring doorbells. Sync update work checks blocked queue sync objects and signals job fences when group sync objects advance.

## Dependencies

This file depends on DRM scheduler, DMA fences/reservation, GEM shmem, firmware interface helpers, Panthor MMU activation and VA lookup, Panthor GEM cache sync, Panthor kernel BO allocation, Panthor heap growth, Panthor devfreq accounting, runtime PM, reset workqueues, and register/firmware bitfield macros.

## Integration Points

- MMU: groups call `panthor_vm_active()` on bind and `panthor_vm_idle()` on unbind; MMU faults force scheduler ticks and faulty groups.
- Firmware: all CSG/CS/global state transitions use firmware interface memory and doorbells.
- GEM/heap: queues allocate kernel BOs; tiler OOM grows per-VM heap pools.
- DRM scheduler: every queue has a scheduler/entity; jobs expose fences and timeout callbacks.
- PM/devfreq: ticks and job submissions mark busy/idle and hold runtime PM refs while active work exists.
- fdinfo: profiling and kernel BO sizes are aggregated per file.

## Risks

The file has complex concurrency: scheduler lock, reset lock, queue fence spinlocks, RCU-delayed queue freeing, workqueue references, and DRM scheduler callbacks interact. Risk areas include missed firmware ack transitions, stale list membership during group destruction/reset, timeout races with sync updates, MMU fault propagation to the right queues, ringbuffer wrap/credit calculation, sync-wait BO mapping lifetime, and blocking allocation in tiler OOM paths. Runtime PM references must stay balanced across ticks and job submission.

## Test/Build Signals

Build signals require `CONFIG_DRM_PANTHOR` with DRM scheduler and firmware interface definitions. Runtime tests should cover group/queue create/destroy, job submission with empty and non-empty streams, profiling flags, ringbuffer wrap, multi-priority group rotation, RT preemption, firmware idle/sync/fault/fatal/progress events, tiler OOM heap growth and failure paths, scheduler suspend/resume, reset success/failure, MMU fault injection, job timeout handling, and fdinfo sampling.
