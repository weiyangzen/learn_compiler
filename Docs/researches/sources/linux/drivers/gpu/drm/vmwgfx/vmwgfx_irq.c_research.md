# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_irq.c

## Purpose

`vmwgfx_irq.c` installs and handles vmwgfx PCI interrupts, manages interrupt masks for waiters, updates fences from interrupt context, wakes FIFO/fence wait queues, delegates slower work to a threaded IRQ handler, and provides fallback polling waits when interrupts or fences are unavailable.

## Important APIs/data structures

- `vmw_irq_handler()` is the hard IRQ handler. It reads and clears SVGA IRQ status, wakes FIFO waiters, and schedules threaded fence or command-buffer processing.
- `vmw_thread_fn()` is the threaded IRQ handler. It updates fences, wakes `fence_queue`, and runs command-buffer IRQ-thread work.
- `vmw_seqno_passed()` determines whether a fence sequence passed, using `last_read_seqno`, `vmw_fences_update()`, FIFO idle fallback, and stale-sequence detection.
- `vmw_fallback_wait()` waits for a sequence or FIFO idle using polling/scheduling and optional interruptibility.
- Waiter helpers `vmw_generic_waiter_add/remove()`, `vmw_seqno_waiter_add/remove()`, and `vmw_goal_waiter_add/remove()` program `SVGA_REG_IRQMASK`.
- `vmw_irq_install()` and `vmw_irq_uninstall()` allocate/free PCI IRQ vectors and register/unregister threaded IRQ handlers.

## Control flow

IRQ installation allocates one to `VMWGFX_MAX_NUM_IRQS` PCI IRQ vectors, clears pending device status through `vmw_irq_preinstall()`, and registers each vector with `request_threaded_irq()`. The number successfully installed is stored in `dev_priv->num_irq_vectors`; uninstall disables the SVGA IRQ mask, clears status, frees each IRQ, and releases PCI vectors.

When an interrupt fires, the hard handler reads status and masks it with `dev_priv->irq_mask`. It clears any pending status bits in the device. FIFO-progress interrupts wake FIFO waiters immediately. Fence and fence-goal bits set `VMW_IRQTHREAD_FENCE` and return `IRQ_WAKE_THREAD`; command-buffer and error bits set `VMW_IRQTHREAD_CMDBUF` and also wake the threaded handler. The threaded handler consumes these pending bits, updates fence objects, wakes fence waiters, and calls command-buffer manager deferred handling.

Waiter add/remove functions maintain per-flag reference counts under `waiter_lock`. The first waiter clears stale status, ORs the flag into the device IRQ mask, and writes `SVGA_REG_IRQMASK`. Removing the last waiter clears the flag and rewrites the mask.

Fallback waiting picks either `vmw_seqno_passed()` or FIFO-idle as the wait condition. FIFO-idle waits block command submission by idling the command-buffer manager or taking the FIFO rwsem. The loop sleeps or yields until the condition is met, timeout expires, or a signal arrives. For FIFO-idle waits, it writes a marker seqno before releasing waiters.

## Dependencies

The file depends on `vmwgfx_drv.h` for device state, register access, IRQ status helpers, command-buffer manager hooks, fence manager hooks, wait queues, and constants. It uses PCI IRQ vector APIs, Linux wait queues, signal handling, threaded IRQ registration, atomics, spinlocks, and SVGA IRQ flag definitions.

## Integration points

- Fence signaling in `vmwgfx_fence.c` relies on `vmw_seqno_waiter_add/remove()` and on IRQ-thread calls to `vmw_fences_update()`.
- Execbuf fence creation and fallback synchronization rely on `vmw_fallback_wait()` and `vmw_seqno_passed()`.
- FIFO reservation code wakes on `fifo_queue` when `SVGA_IRQFLAG_FIFO_PROGRESS` arrives.
- Command-buffer manager IRQ work is dispatched through `vmw_cmdbuf_irqthread()`.
- Device load/unload paths call install/uninstall around SVGA IRQ capability setup.

## Risks

Interrupt mask reference counting must stay balanced; otherwise interrupts may be left disabled while waiters sleep or enabled after no waiters remain. The fence race handled in `vmwgfx_fence.c` depends on the boolean returned by waiter add, so changing semantics here can reintroduce missed fence interrupts. `vmw_fallback_wait()` must avoid excessive CPU usage while still detecting lockups, and its FIFO-idle path changes command submission synchronization. IRQ install currently records partial success; failure cleanup depends on caller behavior and `num_irq_vectors`.

## Test/build signals

Build signals include PCI IRQ API availability and correct SVGA flag constants. Runtime signals include successful interrupt allocation, FIFO-progress wakeups, fence waits completing through IRQ rather than timeout, command-buffer IRQ thread execution, balanced waiter counts under repeated wait/signaled operations, clean IRQ uninstall, and fallback waits returning `-ERESTARTSYS` on signals or logging lockup on timeout.
