# Research: sources/linux/drivers/gpu/drm/xe/xe_tlb_inval_job.c

## Purpose
Implements dependency-scheduled TLB invalidation jobs that can wait on migration/unbind fences and optionally carry a page reclaim list.

## Important APIs/Data Structures
Exports `xe_tlb_inval_job_create()`, `xe_tlb_inval_job_add_page_reclaim()`, `xe_tlb_inval_job_alloc_dep()`, `xe_tlb_inval_job_push()`, `xe_tlb_inval_job_get()`, and `xe_tlb_inval_job_put()`. Internal `struct xe_tlb_inval_job` embeds `xe_dep_job`, references queue/VM/TLB client, stores start/end/type, page reclaim list, refcount, completion fence, and armed state.

## Control Flow
Creation allocates the job and TLB invalidation fence, initializes a DRM scheduler job on a dependency scheduler entity, and takes queue/VM/runtime-PM references. Push replaces a preallocated stub dependency if needed, arms the TLB fence, schedules the job under migrate queue locking, records the scheduler finished fence as the queue’s last TLB fence, and returns that finished fence. Run optionally creates PRL BO state and issues range invalidation.

## Dependencies
Depends on dependency scheduler/job types, exec queues, VM refs, migrate locking, page reclaim, runtime PM, TLB invalidation frontend, and DRM scheduler dependencies.

## Integration Points
Used by VM unbind/page reclaim and migration-related paths that need TLB invalidation ordered after a fence without allocating in reclaim-sensitive push paths.

## Risks
Dependency storage must be preallocated before pushing unsignaled fences in reclaim paths. There are two fence concepts: the internal TLB fence and the scheduler finished fence returned upward; using the wrong one can break fence squashing or lifetime.

## Test/Build Signals
Test create/push/destroy with signaled and unsignaled dependencies, PRL and non-PRL jobs, reclaim path allocation restrictions, runtime PM reference release, and queue last-fence tracking.
