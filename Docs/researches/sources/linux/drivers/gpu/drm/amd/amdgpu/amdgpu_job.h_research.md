# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_job.h

## Purpose
`amdgpu_job.h` declares the AMDGPU job object and public job-management API. It defines command-submission status bits, kernel job IDs, scheduler conversion helpers, and the per-job state needed for VM, fences, IBs, gang submission, isolation, user fences, and resource allocation.

## Important APIs/Data Structures
- `struct amdgpu_job` embeds `struct drm_sched_job` and ends with a flexible `struct amdgpu_ib ibs[]` array.
- Status bits include `AMDGPU_PREAMBLE_IB_PRESENT`, `AMDGPU_HAVE_CTX_SWITCH`, and `AMDGPU_IB_PREEMPTED`.
- Kernel job IDs reserve high `u64` values for VM updates, TTM operations, ring tests, cleaner shader, TLB flushes, and similar internal work.
- `to_amdgpu_job()` and `amdgpu_job_ring()` convert scheduler objects to AMDGPU types.
- Public APIs cover allocation, allocation with one IB, resource setup/free, gang leader setup, free, scheduled submit, direct submit, and scheduler draining.

## Control Flow
The header defines the object that flows from command parsing into DRM scheduler entities. Callers allocate a job, fill IBs and metadata, optionally set resources or gang state, then submit through the scheduler or directly to a ring. Scheduler callbacks in the C file consume the same structure for VMID assignment, execution, timeout, and cleanup.

## Dependencies
It includes DRM GPU scheduler definitions, AMDGPU sync, and AMDGPU ring declarations. It forward-declares `struct amdgpu_fence` and `enum amdgpu_ib_pool_type` to minimize dependencies.

## Integration Points
This contract is used by command submission, VM update jobs, ring tests, media tests, reset recovery, fence handling, and scheduler setup. The `pasid`, VM, user-fence, and resource fields connect jobs to process address spaces and per-queue hardware resource programming.

## Risks
The flexible array means allocation size must exactly match `num_ibs`; callers must not overrun IB storage. `amdgpu_job_ring()` assumes a valid scheduler entity and request queue. Kernel job IDs are manually assigned descending constants and must not collide. Several fields are interpreted by lower-level IB scheduling code, so semantic drift can cause subtle submission bugs.

## Test/Build Signals
Compiler coverage catches struct field users and scheduler prototype drift. Runtime tests should exercise multi-IB jobs, direct kernel jobs, gang submissions, user fences, VM generation changes, and cleanup of initialized versus uninitialized hardware fences.
