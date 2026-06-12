# Research: sources/linux/drivers/vfio/virqfd.c

## Purpose
This file implements VFIO's generic eventfd-to-callback helper for IRQFD-style behavior. It lets VFIO device code attach callbacks to eventfd signals and safely tear them down through a cleanup workqueue.

## Important APIs/data structures
The file uses `struct virqfd` from VFIO internal headers, a global single-thread workqueue `vfio_irqfd_cleanup_wq`, and a global `virqfd_lock` protecting active pointer transitions. Public APIs are `vfio_virqfd_init()`, `vfio_virqfd_exit()`, `vfio_virqfd_enable()`, `vfio_virqfd_disable()`, and `vfio_virqfd_flush_thread()`.

## Control flow
Initialization creates the cleanup workqueue. Enable allocates a virqfd, stores opaque handler/thread/data callbacks, obtains the eventfd from the supplied fd, installs the virqfd pointer under lock, registers a custom waitqueue callback through poll, and immediately handles already-pending `EPOLLIN`. On eventfd wakeup, `EPOLLIN` drains the eventfd counter, runs the fast handler, and optionally schedules the threaded work. `EPOLLHUP` clears the active pointer and queues shutdown. Disable clears the active pointer under lock, queues shutdown if needed, and flushes the cleanup workqueue. Shutdown removes the eventfd waitqueue, flushes injection work, drops the eventfd reference, and frees the virqfd.

## Dependencies
The file depends on eventfd, file descriptor helpers, waitqueues/poll, workqueues, spinlocks, module allocation helpers, and VFIO internal declarations.

## Integration points
VFIO platform IRQ code uses virqfd for mask and unmask eventfd operations. Other VFIO interrupt code can use the same helper to translate user eventfd writes into in-kernel IRQ actions. VFIO core initializes and destroys the virqfd workqueue during module init/exit.

## Risks
The active `struct virqfd **pvirqfd` pointer can be cleared by either ioctl disable or eventfd close, so all transitions must be serialized to avoid double-free or duplicate shutdown work. Handlers run from wakeup context while threaded callbacks run as work items. Disable flushes the cleanup workqueue, which can block callers but ensures no stale callback uses freed state.

## Test/build signals
Build requires VFIO core support. Runtime signals include successful eventfd registration through a VFIO IRQ ioctl, callback execution when userspace writes the eventfd, cleanup on eventfd close, `-EBUSY` when enabling over an existing virqfd, and no callbacks after `vfio_virqfd_disable()` returns.
