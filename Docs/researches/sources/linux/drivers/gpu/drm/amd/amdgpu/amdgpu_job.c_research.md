# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c

## Purpose
`amdgpu_job.c` implements AMDGPU job allocation, submission, cleanup, DRM scheduler backend callbacks, timeout handling, and emergency job stopping. It is the bridge between command submission IBs, VMID assignment, fences, ring scheduling, GPU recovery, and coredump collection.

## Important APIs/Data Structures
- `amdgpu_job_alloc()` and `amdgpu_job_alloc_with_ib()` allocate flexible `struct amdgpu_job` objects and hardware fence storage.
- `amdgpu_job_submit()` arms a DRM scheduler job, releases IB resources against the scheduler fence, and pushes it to an entity.
- `amdgpu_job_submit_direct()` schedules IBs directly on a ring, bypassing the scheduler entity path.
- `amdgpu_job_prepare_job()` handles entity errors, gang switching, isolation fences, and VMID acquisition.
- `amdgpu_job_run()` submits IBs through `amdgpu_ib_schedule()`.
- `amdgpu_job_timedout()` handles soft recovery, per-queue reset, full GPU recovery, wedging, and coredumps.
- `amdgpu_sched_ops` registers the backend with DRM scheduler.

## Control Flow
Job allocation reserves storage for the requested IB count and initializes sync/fence state. Scheduled submission arms the job, takes a finished-fence reference, frees IB allocations with the final fence, and pushes to the scheduler. The scheduler first calls prepare; if dependencies are returned, execution waits. Run checks VM generation and gang resubmission state, schedules IBs unless the finished fence already carries an error, increments the run counter, and returns the hardware fence or error. Timeout handling snapshots IP state, tries soft recovery, then per-ring reset, then full GPU recovery or scheduler timeout suspension.

## Dependencies
The file depends on Linux kthread/scheduler primitives, DRM scheduler/fence APIs, AMDGPU IB/ring/VM/sync/fence helpers, reset handling, device coredump support, XGMI hive coordination, runtime DRM device lifetime checks, and task info lookup by PASID.

## Integration Points
Command submission, VM updates, ring tests, media tests, user queues, and kernel jobs all allocate and submit `amdgpu_job` objects. Reset and recovery paths use timeout callbacks. Coredump paths call each IP block's `dump_ip_state` hook. XGMI hive handling extends timeout diagnostics across linked devices.

## Risks
Timeout handling is complex and stateful; recovery choices depend on module parameters, ring reset support, fence status, and SR-IOV mode. `amdgpu_job_stop_all_jobs_on_sched()` is explicitly documented as duplicate/racy and slated for removal. Direct submission requires callers to free jobs on error. Gang submit uses fence references carefully to avoid circular dependencies. VM generation mismatch cancels jobs after VRAM loss.

## Test/Build Signals
Build coverage should catch DRM scheduler API changes. Runtime signals include ring timeout logs, coredump output, soft recovery success, per-ring reset success/failure, full GPU recovery errors, and scheduler wedging. Tests should cover scheduled and direct submission, IB cleanup, VMID acquisition failures, gang jobs, and reset paths.
