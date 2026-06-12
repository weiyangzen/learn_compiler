# Research: sources/linux/drivers/gpu/drm/drm_syncobj.c

## Purpose

This file implements DRM synchronization objects: userspace-visible handles wrapping `dma_fence` pointers, binary and timeline semantics, syncobj fd import/export, sync-file fence import/export, blocking waits, eventfd notification, signaling, reset, transfer, and query ioctls.

## Important APIs/Data Structures

`struct drm_syncobj` is refcounted and contains an RCU-protected fence pointer, a spinlock, a wait callback list, and an eventfd callback list. Local `struct syncobj_wait_entry` tracks blocking waits for fence materialization/signaling, and `struct syncobj_eventfd_entry` tracks async eventfd waits.

Important exported APIs include `drm_syncobj_find()`, `drm_syncobj_add_point()`, `drm_syncobj_replace_fence()`, `drm_syncobj_find_fence()`, `drm_syncobj_free()`, `drm_syncobj_create()`, `drm_syncobj_get_handle()`, `drm_syncobj_get_fd()`, and `drm_timeout_abs_to_jiffies()`. Ioctl handlers implement create/destroy, fd conversion, transfer, wait, eventfd, reset, signal, timeline signal, and query.

## Control Flow

Handles are stored in each DRM file's `syncobj_xa`; lookup takes a reference under the xarray lock. Binary replacement swaps the syncobj fence and wakes waiters/eventfd entries. Timeline signaling allocates a `dma_fence_chain`, chains it to the previous fence, installs it, and wakes waiters for newly available points.

Wait paths first look up all syncobjs, resolve timeline points if requested, optionally wait for submission/materialization, attach fence callbacks, sleep interruptibly until any or all fences signal, and clean up callbacks and references. Import/export paths either share the syncobj itself through an anonymous inode fd or transfer the current fence through a sync_file.

## Dependencies

The implementation depends on DMA fences and fence chains, sync files, eventfd, anonymous inodes, xarrays in `struct drm_file`, DRM driver feature flags `DRIVER_SYNCOBJ` and `DRIVER_SYNCOBJ_TIMELINE`, user-copy helpers, and scheduler/task wakeups.

## Integration Points

DRM ioctl dispatch routes syncobj UAPI calls here. Drivers use exported helpers to create syncobjs, obtain handles/fds, add timeline points, replace fences, and find fences from user handles during command submission.

## Risks

Synchronization lifetime is complex: callbacks may fire while fences are replaced, timeline points may be added out of order, and wait-for-submit must not be used while locks are held. The file enforces feature flags and ioctl flag masks, but drivers must preserve fence references and point semantics correctly. Using binary ioctls on timeline-style syncobjs can produce incorrect synchronization, as noted in the file overview.

## Test/Build Signals

Runtime tests should cover binary create/signal/reset/wait, timeline signal/query/wait, wait-all and wait-any, wait-for-submit, wait-available, deadlines, eventfd notification, syncobj fd import/export, sync-file fence import/export, transfer between timeline and binary syncobjs, invalid flags/padding, and file-release cleanup of handles.
