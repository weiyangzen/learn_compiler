# Research: sources/linux/drivers/gpu/drm/xe/xe_sync.c

## Purpose
Parses Xe uAPI sync objects, manages input dependencies and output signaling, implements user fences, and builds composite input fences for execution ordering.

## Important APIs/Data Structures
Exports `xe_sync_entry_parse()`, dependency add/wait/needs-wait/signal/cleanup helpers, `xe_sync_in_fence_get()`, and user-fence reference/status helpers. Internal `struct xe_user_fence` stores target mm, user address, value, callback, worker, and signal state.

## Control Flow
Parsing copies `drm_xe_sync` from userspace, validates flags/type/reserved fields, resolves syncobjs or timeline syncobjs, allocates chain fences for timeline signals, and creates user fences for non-exec user-fence signals. Signaling updates syncobjs or attaches a callback that writes user-fence values from an ordered workqueue. Input fence collection rejects explicit in-fences for the queried path and otherwise returns queue/VM last fences, including multi-GT TLB invalidation fences for VM queues.

## Dependencies
Depends on Linux dma-fence, fence arrays, kthread mm access, usercopy, DRM syncobj, Xe device/exec queue/scheduler job/macros, and Xe uAPI sync definitions.

## Integration Points
Used by exec and VM bind ioctl paths to parse waits/signals, attach job dependencies, signal completion to userspace, and track user fences.

## Risks
User fences write into a captured mm from a worker; failed `mmget_not_zero()` or `copy_to_user()` means userspace may not observe the expected value. Timeline chain ownership transfer and cleanup paths must avoid double-free or leaks, especially on parse failures.

## Test/Build Signals
Exercise syncobj, timeline syncobj, user-fence, invalid flags/reserved fields, LR-mode signal rejection, parse error cleanup, signaled and unsignaled callback paths, and multi-GT VM input fence arrays.
