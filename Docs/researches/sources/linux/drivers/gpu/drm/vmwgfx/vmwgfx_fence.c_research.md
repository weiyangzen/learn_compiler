# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_fence.c

## Purpose

`vmwgfx_fence.c` implements vmwgfx fence objects on top of Linux `dma_fence`. It tracks SVGA fence sequence numbers, updates/signals completed fences, exposes fence handles to userspace through TTM base objects, implements wait/signaled/unref/event ioctls, and queues DRM events when fences complete.

## Important APIs/data structures

- `struct vmw_fence_manager` owns the device pointer, fence-list spinlock, ordered `fence_list`, FIFO-down state, and dma-fence context.
- `struct vmw_fence_obj` is declared in the header and embeds `struct dma_fence`, list linkage, a waiter-added flag, and a custom destroy callback.
- `struct vmw_user_fence` wraps a `ttm_base_object` around a `vmw_fence_obj` so userspace can hold fence handles.
- `struct vmw_event_fence_action` is a dma-fence callback that sends a reserved DRM pending event, optionally filling timestamp fields.
- Public functions include `vmw_fence_manager_init()`, `vmw_fence_manager_takedown()`, `vmw_fences_update()`, `vmw_fence_obj_signaled()`, `vmw_fence_obj_wait()`, `vmw_fence_create()`, `vmw_user_fence_create()`, `vmw_fence_fifo_up()`, `vmw_fence_fifo_down()`, `vmw_event_fence_action_queue()`, and the fence ioctls.

## Control flow

Fence-manager initialization allocates a manager, initializes its lock/list, marks the FIFO down, and allocates one dma-fence timeline context. `vmw_fence_fifo_up()` later allows new fence objects to enter the manager list.

Fence creation calls `vmw_fence_obj_init()`, which initializes the embedded dma fence with `vmw_fence_ops`, stores the destroy callback, and appends the object to the manager's ordered list if the FIFO is up. The list reference is implicit and is dropped when the fence is signaled or destroyed.

Signaling is driven by `vmw_fences_update()`. Under the manager lock, `__vmw_fences_update()` reads the current device fence seqno, walks the ordered fence list, and signals every fence whose seqno has passed according to the wrap rule. For each signaled fence it removes any IRQ waiter previously added by `vmw_fence_enable_signaling()`, calls `dma_fence_signal_locked()`, and updates `dev_priv->last_read_seqno`.

`vmw_fence_enable_signaling()` handles a race where the device can signal between reading the seqno and enabling fence interrupts. It reads the seqno, returns false if the fence already passed, otherwise adds a seqno waiter and retries if interrupt programming transitioned from disabled to enabled.

Userspace fence handles are created with `ttm_base_object_init()` and released through `vmw_user_fence_base_release()`. Wait, signaled, and unref ioctls look up the TTM base object, type-check it by release callback, operate on the embedded fence, and drop the lookup reference. Event ioctls either look up an existing fence or create a new fence marker through `vmw_execbuf_fence_commands()`, reserve a DRM event, attach a dma-fence callback, and copy fence info back to userspace.

## Dependencies

The file depends on `vmwgfx_drv.h` for device helpers, fence sequence reads, private file state, execbuf fence helpers, IRQ waiter functions, and DRM/TTM integration. It uses `dma_fence`, TTM object handles, DRM event reservation/sending, jiffies-based timeouts, spinlocks, and userspace ioctl structures from the vmwgfx UAPI.

## Integration points

- Execbuf and KMS code create fences through `vmw_execbuf_fence_commands()`, which calls `vmw_fence_create()` or `vmw_user_fence_create()`.
- IRQ processing calls `vmw_fences_update()` and wakes `fence_queue`.
- Waiter add/remove paths call `vmw_seqno_waiter_add()` and `vmw_seqno_waiter_remove()` in `vmwgfx_irq.c`.
- Userspace accesses this file through fence wait, signaled, unref, and event ioctls.
- DRM event delivery uses `drm_event_reserve_init()`, `drm_send_event_locked()`, and `drm_event_cancel_free()`.

## Risks

The main risks are sequence-number wrap mistakes, missed interrupts during signaling enable, races between fence destruction and manager-list traversal, and reference leaks around TTM base objects or dma-fence callbacks. `vmw_fence_fifo_down()` intentionally waits/signals every remaining fence while the FIFO is being shut down; mistakes there can leave takedown with a nonempty list or signal fences prematurely. The event path runs callbacks in atomic context, so allocation, event locking, and timestamp writes must stay carefully bounded.

## Test/build signals

Build signals include successful compilation with `CONFIG_DRM`, `CONFIG_TTM`, and dma-fence support. Runtime signals include fence creation after execbuf submission, `DRM_VMW_FENCE_WAIT` timeout and success behavior, `DRM_VMW_FENCE_SIGNALED` updating `passed_seqno`, unref handle cleanup, event delivery with and without timestamps, FIFO-down teardown with no remaining fences, and interrupt-driven wakeups without fallback timeouts.
