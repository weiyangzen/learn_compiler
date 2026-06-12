# Research: sources/linux/drivers/gpu/drm/msm/msm_submitqueue.c

## Purpose
This file manages per-context MSM submitqueues, scheduler entities, queue IDs, fault counters, default queues, VM_BIND queues, and sysprof context settings.

## Important APIs/Data Structures
Public functions are `msm_context_set_sysprof()`, `__msm_context_destroy()`, `msm_submitqueue_destroy()`, `msm_submitqueue_get()`, `msm_submitqueue_close()`, `msm_submitqueue_create()`, `msm_submitqueue_init()`, `msm_submitqueue_query()`, and `msm_submitqueue_remove()`. It operates on `struct msm_context` and `struct msm_gpu_submitqueue` from `msm_gpu.h`.

## Control Flow
Queue creation validates GPU availability and flags. VM_BIND queues require a user-managed VM, priority zero, and allocate embedded scheduler entity storage targeting the VM bind scheduler. Legacy submitqueues map userspace priority to ring/scheduler priority and share per-context entities. Queues are added under `ctx->queuelock`, get unique IDs, and initialize fence IDR and lock state. Close removes all queues, flushes VM_BIND entities, drops refs, and closes the VM.

## Dependencies
It depends on DRM scheduler entities, Linux kref and IDR, runtime PM for sysprof, MSM GPU priority conversion, MSM VM close, and UAPI submitqueue flags/queries.

## Integration Points
Submit and VM_BIND ioctl paths acquire queues through `msm_submitqueue_get()`. GPU recovery increments queue fault counters, and `MSM_SUBMITQUEUE_PARAM_FAULTS` query exposes them to userspace. Context destruction frees scheduler entities and the context VM.

## Risks
The preemption flag check is subtle and tied to external `enable_preemption`. VM_BIND queues use a flexible embedded entity and must be allocated with the correct struct size. Queue removal cannot remove ID zero. Sysprof changes manipulate both runtime PM and `sysprof_active` refcounts and must unwind old values after applying new ones.

## Test/Build Signals
Signals include queue create/remove/query ioctls, default queue ID zero behavior, VM_BIND queue rejection for legacy contexts, fault count query copying correct lengths, and no scheduler entity leaks on context close.
