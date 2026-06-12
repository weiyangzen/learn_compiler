# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.c

## Purpose

This file implements AMDGPU device coredump support through Linux devcoredump. On GPU reset or job timeout paths, it captures device, firmware, IP, page-fault, ring, and IB information, formats it once in deferred work, and exposes the result through `/sys/class/drm/card*/device/devcoredump/data`. When `CONFIG_DEV_COREDUMP` is disabled, it provides no-op stubs.

## Important APIs and Data Structures

- `amdgpu_coredump()` captures a coredump snapshot and queues formatting work.
- `amdgpu_coredump_init()` initializes `adev->coredump_work`.
- `amdgpu_coredump_fini()` flushes deferred coredump formatting before hardware/IP teardown.
- `struct amdgpu_coredump_info` stores device pointer, reset task info, reset time, VRAM-loss flags, timed-out ring, copied ring snapshots, formatted output buffer, PASID, and flexible IB metadata.
- `amdgpu_devcoredump_format()` emits the textual coredump content with `drm_coredump_printer`.
- `amdgpu_devcoredump_read()` and `amdgpu_devcoredump_free()` are devcoredump callbacks.

## Control Flow

`amdgpu_coredump()` returns immediately if formatting work is already busy. Otherwise it allocates a snapshot, copies job PASID/task/IB metadata when available, records the timed-out ring, scans all rings and copies those with unsignaled fences or the timed-out ring, records reset time, stores the snapshot on `adev->coredump`, queues unbound work, and logs the sysfs path.

Deferred work formats the coredump in two passes: first with a NULL buffer to compute size, then into a `kvzalloc()` buffer. It submits the formatted object to `dev_coredumpm()`, after which devcoredump owns the object and will call the read/free callbacks. Formatting includes kernel/module/time, process, SOC/memory/GDS, HW IP versions, discovery dump, firmware versions, timed-out ring, page fault info, per-IP state dumps, copied ring contents, VRAM-loss status, and optional IB contents. IB dumping can lock the VM by PASID and read either CPU-accessible BO memory or VRAM through MM access.

## Dependencies

The file depends on Linux devcoredump, DRM coredump printer, generated kernel release, AMDGPU device/ring/job/VM/BO/IP/discovery/firmware structures, ATOM VBIOS context, TTM mapping, resource cursors, and scheduler job state.

## Integration Points

- Reset and timeout code calls `amdgpu_coredump()` with the failing job and VRAM-loss status.
- Device initialization/finalization calls coredump init/fini.
- The Linux devcoredump subsystem exposes the formatted buffer to userspace.
- VM/PASID task tracking and BO mappings provide process and IB content details.

## Risks

- The snapshot is collected during failure paths with `GFP_NOWAIT`; allocation failures must degrade gracefully.
- Ring and IB content are copied while the GPU is in an error/reset context; races with teardown are mitigated by deferred-work flushing but still require careful lifetime handling.
- Formatting can be large, capped at 256 MiB; very large rings or IBs can stress memory.
- IB content lookup depends on PASID VM availability and BO CPU/VRAM accessibility.
- Existing devcoredump replacement can immediately free the previous object, so no pointer may be used after `dev_coredumpm()`.
- The formatting code is verbose and should avoid sleeping or touching torn-down IP blocks after teardown starts.

## Test and Build Signals

- Build should be checked with `CONFIG_DEV_COREDUMP=y` and disabled, verifying no-op stubs satisfy callers.
- Runtime validation can force a GPU hang/reset and confirm `/sys/class/drm/cardX/device/devcoredump/data` appears and contains SOC, firmware, ring, fault, and IB sections.
- Tests should include jobs with and without PASID, no allocation for ring snapshots, replacement of an existing devcoredump, and device removal while formatting work is pending.
