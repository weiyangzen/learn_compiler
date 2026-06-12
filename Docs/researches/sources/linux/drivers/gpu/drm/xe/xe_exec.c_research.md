# Research: sources/linux/drivers/gpu/drm/xe/xe_exec.c

## Purpose
`xe_exec.c` implements the user GPU command submission IOCTL. Its design intentionally avoids exec-time BO lists and bind operations; users synchronize explicit exec and bind operations through in/out fences.

## Important APIs/data structures
The public API is `xe_exec_ioctl()`. Internal flow uses `struct drm_xe_exec`, `struct xe_exec_queue`, `struct xe_sync_entry`, `struct drm_gpuvm_exec`, `struct drm_exec`, `struct xe_sched_job`, and VM validation helpers. `xe_exec_fn()` plugs validation/rebind into the DRM GPUVM locking loop.

## Control flow
The IOCTL validates reserved fields, queue ID, batch-buffer count, reset status, and per-queue job limit. It parses sync objects, counts user fences, copies parallel batch addresses when needed, and acquires the appropriate hardware-engine-group execution mode. It locks the VM, optionally write-locks to repin userptrs, handles zero-batch sync-only submissions, blocks on suspend, locks/validates/rebinds non-LR VMs, rejects closed/banned VMs, validates PXP, creates a sched job, adds rebind and sync dependencies, rechecks userptr repin under the SVM notifier lock, arms the job, installs output fences/user fences, records the queue last fence, pushes the job, updates VM LRU bulk position, and resumes faulting LR jobs when applicable. Error paths release syncs, queue refs, execution modes, validation contexts, and VM locks.

## Dependencies
The file depends on DRM exec/GPUVM primitives, Xe device, exec queue, hardware engine groups, runtime PM suspend blocking, ring ops, sched jobs, sync parsing, SVM, tracing, and VM validation/rebind.

## Integration points
DRM IOCTL dispatch calls `xe_exec_ioctl()`. Exec queues supply backend ops and VM association. VM bind and userptr invalidation logic integrate through validation/rebind and retry loops.

## Risks
The point of no return after `xe_sched_job_arm()` means later errors must be represented on the job rather than unwound normally. Userptr invalidation can force retry. Locking differs between LR and non-LR VMs. Only one user fence is allowed. Job count limiting returns `-EAGAIN`.

## Test/build signals
Runtime signals include `-EINVAL` for malformed args, `-ENOENT` for missing queues, `-ECANCELED` for reset/banned state, `-EAGAIN` on job pressure or retry, and successful fence signaling after job submission. Build signals include DRM GPUVM exec API compatibility.
