# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.c

## Purpose

`amdgpu_userq.c` implements AMDGPU user-mode queue management. It handles the user queue ioctl, queue creation/destruction, doorbell pinning, user VA validation, fence and hang-detection integration, queue map/preempt/restore/unmap state transitions, VM validation for evicted/userptr BOs, suspend/resume, reset handling, and scheduling stop/start for isolation enforcement.

## Important APIs/Data Structures

- `amdgpu_userq_get_supported_ip_mask()` reports which hardware IP types have `adev->userq_funcs[]` installed.
- `amdgpu_userq_input_args_validate()` validates `union drm_amdgpu_userq` create/free inputs before ioctl dispatch.
- `amdgpu_userq_ioctl()` handles `AMDGPU_USERQ_OP_CREATE` and `AMDGPU_USERQ_OP_FREE`.
- `amdgpu_userq_create()` constructs `struct amdgpu_usermode_queue` objects, validates queue/rptr/wptr VAs, pins doorbells, allocates fence driver state, creates MQDs, maps queues, and publishes them in xarrays.
- `amdgpu_userq_destroy()` cancels work, cleans VA tracking, waits for fences, unmaps, removes debugfs, unpins BOs, and drops runtime PM.
- `amdgpu_userq_preempt_helper()`, `amdgpu_userq_restore_helper()`, `amdgpu_userq_unmap_helper()`, and `amdgpu_userq_map_helper()` implement the queue state machine around version/IP-specific userq callbacks.
- `amdgpu_userq_vm_validate()` validates the whole process VM, including invalidated BOs, moved BOs, userptr HMM ranges, page-table updates, and eviction-fence rearming.
- `amdgpu_userq_suspend()`, `amdgpu_userq_resume()`, `amdgpu_userq_pre_reset()`, and `amdgpu_userq_post_reset()` integrate queues with power and reset flows.

## Control Flow

Create ioctl validation rejects unsupported IPs, bad secure-queue combinations, invalid queue VAs, non-power-of-two queue sizes, sub-page queues, and missing read/write pointer VAs. Creation resumes the device with runtime PM, allocates a queue, records the VM and priority, reserves the VM root BO, validates the queue/rptr/wptr mappings, pins and translates the doorbell BO, allocates fence driver state, creates the MQD through IP-specific callbacks, ensures an unsignaled eviction fence, maps the queue unless isolation has halted scheduling, and publishes the queue in both the per-file `userq_xa` and global doorbell xarray under reset-domain protection.

Free ioctl erases the queue from the per-file xarray and drops the kref. Final destruction cancels resume and hang-detect work, cleans queue VA markers under the VM root reservation, waits for the last fence, unmaps and destroys MQD/fence state, removes global doorbell mapping, unpins doorbell and wptr BOs, frees the queue, and releases runtime PM.

Eviction and restore are split. Eviction waits for outstanding queue fences, preempts queues, and schedules reset detection on failure. Restore work first checks the eviction fence, validates the VM and userptr ranges, waits for page-table updates, rearms the eviction fence, and restores preempted queues whose VAs are still mapped.

Fence IRQ handling looks up the queue by doorbell, processes fence completions, cancels hang detection when progress is made, and restarts hang detection if fences remain pending. Hang work tries per-queue reset first where supported, falling back to full GPU recovery.

## Dependencies

- DRM auth, exec, runtime PM, and driver helpers.
- AMDGPU reset, VM, HMM, userq public definitions, and userq fence driver.
- IP-specific `struct amdgpu_userq_funcs` callbacks for MQD create/destroy, map, unmap, preempt, restore, and detect/reset.
- TTM/BO validation, VM page-table updates, dma-resv fences, xarrays, delayed work, krefs, and reset-domain semaphores.

## Integration Points

- Userspace integrates through the AMDGPU userq DRM ioctl and receives a queue ID on create.
- Doorbell BOs are pinned in `AMDGPU_GEM_DOMAIN_DOORBELL` and indexed through `amdgpu_doorbell_index_on_bar()`.
- VM code is tightly coupled through mapping lookup, invalidated/done lists, userptr HMM ranges, page-table updates, and eviction fences.
- Reset code calls pre/post reset helpers and userq can schedule GPU recovery through `amdgpu_userq_reset_work()`.
- Runtime PM is held for the lifetime of each created queue.
- Debugfs queue entries are initialized and removed around queue lifetime.

## Risks

- Queue publication uses both per-file and global doorbell xarrays. Error unwinds and reset paths must keep them synchronized to avoid stale IRQ lookups.
- VA tracking sets `bo_va->userq_va_mapped` on mappings. Cleanup failures or unmap races can leave queues marked vital or allow restore without valid backing mappings.
- `amdgpu_userq_create()` unlocks `userq_mutex` on success and some error paths, so callers must ensure the mutex is actually held according to surrounding code not shown in this file excerpt's local context.
- Userptr restore is complex: it drops locks to fetch HMM pages, then retries validation. Missing invalidation or stale range reuse can lead to bad page-table updates.
- Hang detection runs through delayed work and IRQ context. IRQ handlers cannot wait for reset work, so cancellation and restart ordering matters.
- Reset handling marks mapped queues hung before forcing fence completion; post-reset only remaps hung queues if VRAM was not lost.

## Test/Build Signals

- Build signal: ioctl UAPI, userq fence, VM, reset, and all IP-specific userq callbacks must resolve.
- Ioctl signal: invalid create/free inputs return `-EINVAL`, unsupported devices return `-ENOTSUPP`, and successful create returns a queue ID.
- Runtime signal: queue create/map, doorbell fence IRQ processing, and queue free should leave no pinned doorbell/wptr BOs or xarray entries.
- Eviction signal: BO eviction should preempt queues, validate the VM, rearm eviction fences, and restore queues when mappings remain valid.
- Reset signal: per-queue reset support should be attempted for supported ring types; full GPU recovery should complete and post-reset remap queues when possible.
- Power signal: suspend/resume should preempt/restore in S0ix and unmap/map in normal suspend paths.
