# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_exec.h

## Purpose
`nouveau_exec.h` declares the VM_BIND/EXEC job object used by the newer Nouveau EXEC ioctl path and exposes the ioctl entry point.

## Important APIs/Data Structures
`struct nouveau_exec_job_args` carries file, scheduler, channel, in/out sync arrays, and an array of `drm_nouveau_exec_push` descriptors copied from userspace. `struct nouveau_exec_job` embeds `struct nouveau_job`, stores the hardware `nouveau_fence`, target channel, and copied push list. `to_nouveau_exec_job()` recovers the concrete job from the scheduler base. `nouveau_exec_push_max_from_ib_max()` derives the allowed push count from GPFIFO ring capacity.

## Control Flow
The header defines the contract used by `nouveau_exec.c`: initialize a job from copied arguments, submit through the common Nouveau scheduler, and handle ioctl dispatch through `nouveau_exec_ioctl_exec()`.

## Dependencies
It depends on `nouveau_drv.h`, `nouveau_sched.h`, DRM file/device types, Nouveau UAPI sync and exec-push records, channels, and fences.

## Integration Points
The EXEC ioctl path connects ABI16 channel lookup to the common scheduler and syncobj machinery. The push-count helper is used before copying/initializing jobs to reject rings that cannot reserve enough IB slots and one extra fence slot.

## Risks
The max-push calculation intentionally uses half of the ring and subtracts one more slot for the fence; callers must enforce it before allocation and submission. The job owns copied sync/push arrays and must free them only after the scheduler lifecycle completes.

## Test/Build Signals
Build signals are successful linkage with `nouveau_exec.c` and `nouveau_sched.c`. Runtime signals include `DRM_NOUVEAU_EXEC` rejecting oversized push counts and successfully signaling out-sync fences.
