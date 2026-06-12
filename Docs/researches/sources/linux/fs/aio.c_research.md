# Research: sources/linux/fs/aio.c

## Purpose
This file implements the legacy Linux kernel asynchronous I/O syscall interface. It creates per-mm AIO contexts, maps a user-visible completion ring, submits read/write/fsync/poll requests, records completions, supports cancellation/destruction, and implements `io_getevents`/`io_pgetevents` waiting semantics.

## Important APIs/Data Structures
- Syscalls: `io_setup`, `io_destroy`, `io_submit`, `io_cancel`, `io_getevents`, `io_pgetevents`, plus compat/time32 variants.
- `struct kioctx` is the per-context state: user refs, in-flight request refs, ring metadata/pages, per-cpu slot accounting, active request list, wait queue, locks, and context table ID.
- `struct aio_ring` is the user-mapped ring header followed by `struct io_event` entries.
- `struct aio_kiocb` wraps read/write `kiocb`, fsync work, or poll wait state and stores completion result/eventfd/cancellation state.
- `kiocb_set_cancel_fn()` lets async file operations register cancellation callbacks for AIO read/write requests.

## Control Flow
Boot-time `aio_setup()` creates the pseudo filesystem, anonymous mount, and slab caches. `io_setup()` allocates a `kioctx`, builds a pseudo file for the completion ring, allocates ring folios, mmaps the ring into the current process, initializes per-cpu/global request-slot accounting, and publishes the context in `current->mm->ioctx_table` under RCU.

`io_submit()` looks up the context by reading the ring ID from user memory and validating the user address, then loops through user iocb pointers. Each iocb is copied and validated, a request object and ring slot are reserved, optional eventfd state is acquired, and the opcode dispatches to read, write, fsync, or poll. Reads/writes set up `kiocb`, import buffers/iovecs, verify the IO range, and call the file's `read_iter`/`write_iter`; synchronous completions are normalized through `aio_rw_done()`, while queued completions call `aio_complete_rw()` later. Fsync runs in a work item under captured credentials. Poll registers a waitqueue entry and either completes synchronously, completes inline from a wakeup, or schedules completion work.

Completions flow through `iocb_put()` when both the submitter and async operation references are gone. `aio_complete()` writes an `io_event` into the ring under `completion_lock`, advances tail with memory barriers and cache flushes, signals eventfd, and wakes waiters whose minimum event count is satisfied. `io_getevents` reads events from the ring under `ring_lock`, optionally waits with an hrtimer and custom wait entry, and returns early on errors, enough events, timeout, or signals.

Context destruction removes the context from the mm table, marks it dead, wakes waiters, unmaps the ring, cancels active requests through registered callbacks, kills refs, waits for in-flight requests when required, and finally frees ring pages and slabs through RCU work.

## Dependencies
The implementation depends on VFS file operations, `kiocb`, eventfd, block plugging, user-copy/iovec import helpers, per-cpu refs, RCU, mm mmap/munmap, pseudo filesystems, folios/page migration, sysctl, signal masks, hrtimers, wait queues, and Linux compat syscall infrastructure.

## Integration Points
The syscall table exposes the functions to userspace. File systems and drivers integrate by implementing async-capable `read_iter`, `write_iter`, `fsync`, and `poll`, and by calling `kiocb_set_cancel_fn()` for cancellable AIO. The completion ring is a pseudo-file mapping backed by the private `aio` filesystem and participates in page migration through `aio_ctx_aops`.

## Risks
This code is concurrency-heavy: ring head is user-writable, tail is kernel-owned, completions may run in IRQ context, and page migration can race with ring teardown. Request-slot accounting combines global atomic and per-cpu batches; mistakes can overflow the completion ring or leak capacity. Poll cancellation handles waitqueues that may be freed early and relies on RCU plus strict store ordering. Context destruction must not return before user buffers are no longer used. Legacy compat/time32 paths increase ABI risk.

## Test/Build Signals
Build signals include syscall/compat configuration, pseudo-fs setup, and folio migration hooks. Runtime validation should include setup/destroy stress, ring mmap/remap, many concurrent submits, partial submit failures, async and sync read/write completion, eventfd notification, fsync work, poll wake/cancel/POLLFREE paths, `io_cancel`, signal-interrupted `io_getevents`, timeout behavior, compat syscalls, and context teardown with in-flight IO.
