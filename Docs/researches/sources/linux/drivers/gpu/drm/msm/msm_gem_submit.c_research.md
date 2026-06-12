# Research: sources/linux/drivers/gpu/drm/msm/msm_gem_submit.c

## Purpose
This file implements the legacy MSM GEM submit ioctl path. It validates userspace command submissions, looks up buffer handles, handles dependencies and sync objects, pins buffer objects into a GPU VM, patches relocs when allowed, creates scheduler fences, and queues work onto a GPU ring scheduler.

## Important APIs/Data Structures
The central object is `struct msm_gem_submit`, allocated by `submit_create()` and freed by `__msm_gem_submit_destroy()`. The main external entry points are `msm_ioctl_gem_submit()` and `msm_submit_retire()`. Important helpers include `submit_lookup_objects()`, `submit_lookup_cmds()`, `submit_lock_objects()`, `submit_fence_sync()`, `submit_pin_objects()`, `submit_reloc()`, and `submit_attach_object_fences()`.

## Control Flow
`msm_ioctl_gem_submit()` rejects invalid pipe, flags, missing GPU, unusable VM, or VM_BIND queue misuse. It optionally allocates an output fence fd, creates the submit, locks the submitqueue, parses input fence and syncobj dependencies, copies BO and command arrays from userspace, locks reservations, adds implicit dependencies, pins objects, validates command bounds, applies relocs, arms the DRM scheduler job, registers a fence id, attaches reservation fences, dumps RD data, pushes the job, resets input syncobjs, and signals output syncobjs.

## Dependencies
It depends on DRM file handle tables, DRM scheduler jobs, DMA fences/reservations, sync files, DRM syncobjs, DRM GPUVM, MSM GEM pin/map helpers, MSM submitqueues, MSM ringbuffers, and MSM RD/debug tracing.

## Integration Points
It is the userspace UAPI bridge for `DRM_IOCTL_MSM_GEM_SUBMIT`. It integrates with `msm_ringbuffer.c` via scheduler job execution, `msm_gpu.c` through `msm_gpu_submit()`, `msm_syncobj.c` for explicit dependencies, and `msm_gem_vma.c` for VM_BIND-aware reservation and validation paths.

## Risks
Most risk is UAPI validation and cleanup ordering. Every copied userspace structure must be bounds checked before use. Reloc processing maps command BOs for CPU writes and requires sorted aligned offsets. Error paths must unpin BOs, release VM BO refs, remove fence IDs, and avoid leaking syncobjs or fds. VM_BIND contexts skip command parsing, which makes queue-type checks important.

## Test/Build Signals
Useful signals include submit ioctl tests with invalid flags, invalid handles, fence fd input/output, syncobj input/output, relocation rejection, queue removal, and VM unusable handling. Build requires DRM scheduler, sync file, syncobj, and MSM GEM definitions.
