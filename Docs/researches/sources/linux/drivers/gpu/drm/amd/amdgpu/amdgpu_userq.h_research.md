# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.h

## Purpose
`amdgpu_userq.h` declares the core userspace queue model for AMDGPU user mode queues. It describes per-process queue managers, individual queue objects, queue-owned memory objects, doorbell metadata, and the lifecycle entry points used by ioctl, reset, suspend/resume, eviction, and hang-detection code.

## Important APIs/Data Structures
- `AMDGPU_MAX_USERQ_COUNT` caps user queues at 512 per relevant scope.
- `enum amdgpu_userq_state` models queue lifecycle and failure states: unmapped, mapped, preempted, hung, and invalid VA.
- `struct amdgpu_userq_obj` wraps queue backing objects with CPU pointer, GPU address, and `amdgpu_bo`.
- `struct amdgpu_usermode_queue` is the central queue record: queue type, state, doorbell info, MQD properties, VM pointer, queue BOs, fence driver state, `last_fence`, XCP/priority, debugfs node, hang-detect work, kref, and tracked VA list.
- `struct amdgpu_userq_funcs` is the hardware/backend operations table for MQD create/update/destroy, map/unmap, preempt/restore, and detect/reset.
- `struct amdgpu_userq_mgr` owns a per-process `xarray` of queues, a mutex, the device/file pointer, resume work, and per-ring-type queue counts.
- Public APIs include `amdgpu_userq_ioctl`, manager init/fini, queue get/put, object create/destroy, eviction fence handling, doorbell lookup, suspend/resume, reset hooks, hang detection, fence IRQ processing, and VA validation.

## Control Flow
User queue operations enter through `amdgpu_userq_ioctl` and resolve queues through `amdgpu_userq_mgr.userq_xa`. Backend-specific `amdgpu_userq_funcs` implement hardware mapping and MQD operations. Reset and power transitions use `amdgpu_userq_suspend`, `amdgpu_userq_resume`, `amdgpu_userq_pre_reset`, and `amdgpu_userq_post_reset`. Hang handling uses per-queue delayed work and fence IRQ processing to detect or complete work.

## Dependencies
This header depends on AMDGPU core types, DRM file/device types, `amdgpu_eviction_fence.h`, Linux `xarray`, mutexes, krefs, workqueues, and dma-fence integration declared elsewhere. It also exposes interfaces consumed by `amdgpu_userq_fence.c` and queue backend implementations not in this work item.

## Integration Points
The queue manager is embedded in `amdgpu_fpriv`, while each queue references `amdgpu_device`, `amdgpu_vm`, BOs, doorbells, debugfs, eviction fences, and userq fence drivers. Reset isolation APIs link this code to scheduler control. VA validation APIs connect user queues to GEM VA map/unmap handling.

## Risks
Queue lifetime depends on correct pairing of `amdgpu_userq_get` and `amdgpu_userq_put`. The queue `xarray`, fence driver `xarray`, delayed hang work, and VM/BO references must be synchronized carefully to avoid use-after-free. Doorbell and VA validation mistakes can expose invalid GPU memory access. Reset and eviction paths are cross-cutting and need strict ordering.

## Test/Build Signals
Build coverage comes from AMDGPU DRM compilation with user queue support enabled. Runtime signals include user queue ioctl success/failure, debugfs queue entries, hang-detect behavior, suspend/resume paths, reset recovery, and fence IRQ processing. Header regressions should surface as compile errors in userq implementation files.
