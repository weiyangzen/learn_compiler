# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_exec.c

## Purpose
`nouveau_exec.c` implements the new asynchronous `DRM_NOUVEAU_EXEC` ioctl for UVMM clients. It validates user push descriptors and syncobjs, creates a scheduled job, emits GPFIFO pushes, and returns completion through scheduler fences/syncobjs.

## Important APIs/Data Structures
The file provides `nouveau_exec_job_init()` and `nouveau_exec_ioctl_exec()`. Internally, `nouveau_exec_job_ops` supplies common scheduler callbacks: `.submit`, `.armed_submit`, `.run`, `.free`, and `.timeout`. `nouveau_exec_ucopy()` copies user push and sync arrays using `u_memcpya()`.

## Control Flow
The ioctl obtains ABI16 state, requires UVMM to be initialized, finds the requested channel, rejects killed or non-GPFIFO channels, enforces the GPFIFO-derived push limit, copies arrays, and calls `nouveau_exec()`. Job submit creates but does not emit a hardware fence, locks and validates `drm_gpuvm_exec`, then after arming adds the scheduler done fence to reservations. Job run waits for GPFIFO space, pushes each IB address/length/no-prefetch flag, posts the GPFIFO, and emits the Nouveau fence. Timeout kills the channel and asks the DRM scheduler to reset.

## Dependencies
Dependencies include ABI16 channel tracking, `nouveau_sched`, `nouveau_fence`, UVMM/GPUVM exec locking, NVIF channel GPFIFO helpers, and Nouveau UAPI sync/exec structures.

## Integration Points
This is the EXEC half of the VM_BIND/EXEC UAPI described in the file overview. It relies on VM_BIND fences being attached through GPUVM reservation validation so execution sees up-to-date mappings.

## Risks
Failures after fence creation must avoid leaking or double-freeing the fence. The job assumes UVMM clients and rejects legacy GEM clients. Timeout handling kills the channel, so false timeouts are disruptive.

## Test/Build Signals
Signals include successful `DRM_NOUVEAU_EXEC` submission on NV50+ GPFIFO channels, correct syncobj wait/signal behavior, rejection of oversized `push_count`/`va_len`, and no GPUVM lock validation errors.
