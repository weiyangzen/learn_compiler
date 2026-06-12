# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_fence.h

## Purpose

`vmwgfx_fence.h` declares the vmwgfx fence abstraction used by execbuf, IRQ, KMS validation, and userspace fence ioctls. It exposes the `vmw_fence_obj` wrapper around `dma_fence`, reference helpers, fence-manager lifecycle, wait/signaled/create APIs, FIFO up/down notifications, ioctl entry points, and event queueing.

## Important APIs/data structures

- `VMW_FENCE_WAIT_TIMEOUT` defines the default fence wait timeout as `5 * HZ`.
- `struct vmw_fence_obj` embeds `struct dma_fence base`, records whether a sequence-number IRQ waiter was added, links into the manager list through `head`, and stores a destroy callback.
- `vmw_fence_obj_reference()` and `vmw_fence_obj_unreference()` are thin wrappers around `dma_fence_get()` and `dma_fence_put()` with null handling.
- Manager APIs: `vmw_fence_manager_init()`, `vmw_fence_manager_takedown()`, `vmw_fence_fifo_up()`, and `vmw_fence_fifo_down()`.
- Fence APIs: `vmw_fences_update()`, `vmw_fence_obj_signaled()`, `vmw_fence_obj_wait()`, `vmw_fence_create()`, and `vmw_user_fence_create()`.
- Userspace/event APIs: `vmw_fence_obj_wait_ioctl()`, `vmw_fence_obj_signaled_ioctl()`, `vmw_fence_obj_unref_ioctl()`, `vmw_fence_event_ioctl()`, and `vmw_event_fence_action_queue()`.

## Control flow

The header is included by code that needs either direct fence-object references or ioctl declarations. Producers create kernel or user fences after emitting SVGA fence markers. Consumers update or wait on fences using the exported functions, while the implementation owns the lock ordering and sequence-number checks. Reference helpers make it explicit that callers pass around `struct vmw_fence_obj *` but lifetime is governed by the embedded dma-fence refcount.

## Dependencies

The header depends directly on Linux `dma-fence.h` and `dma-fence-array.h`, and forward-declares DRM and vmwgfx types to avoid forcing heavier includes. Implementations and users still require vmwgfx driver-private definitions for `struct vmw_private`, `struct drm_file`, and ioctl data.

## Integration points

- Execbuf uses this API to create fences, copy fence state to userspace, export sync files, and fence validated BOs.
- IRQ code updates fences and manages waiter interrupts.
- KMS helpers finish validation with optional fence creation.
- Userspace ioctl registration references the declared fence ioctl functions.

## Risks

Because `struct vmw_fence_obj` exposes the embedded `dma_fence`, callers can accidentally mix raw dma-fence lifetime operations with vmwgfx helper semantics. The `waiter_added` flag is protected by the fence manager lock in implementation; external code should not mutate it. The timeout macro is global to several paths, so changing it affects execbuf, KMS, FIFO-down, and error recovery behavior.

## Test/build signals

The primary build signal is that all vmwgfx translation units agree on the opaque `struct vmw_fence_manager` and `struct vmw_fence_obj` layout. Runtime validation is indirect: fence ioctls, execbuf fence reports, IRQ fence wakeups, KMS validation fences, and device teardown should all behave without refcount leaks or list corruption.
