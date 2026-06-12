# Research: sources/linux/drivers/tty/tty_buffer.c

## Purpose

`tty_buffer.c` implements TTY flip-buffer allocation, producer insertion, consumer flushing to line discipline/client operations, memory limiting, and workqueue scheduling. It is the buffering layer between low-level TTY drivers that receive characters and the TTY line discipline or port client that consumes them.

The design supports IRQ/atomic producers, single-threaded consumer delivery, optional per-byte flags, lookahead callbacks for partial consumption, and bounded memory use per TTY port.

## Important APIs/Data Structures

The file operates on `struct tty_port` and its embedded `struct tty_bufhead`. The buffer head tracks a sentinel buffer, `head`, `tail`, free-list, memory usage/limit, priority count, mutex, work item, and optional workqueue pointer.

`struct tty_buffer` instances hold character data, optional flag data, read/commit/used/lookahead offsets, size, next pointer, and free-list linkage. Data and flags are stored in a flexible allocation sized as `2 * size` when needed.

Key exported APIs include `tty_buffer_lock_exclusive()`, `tty_buffer_unlock_exclusive()`, `tty_buffer_space_avail()`, `tty_buffer_request_room()`, `__tty_insert_flip_string_flags()`, `tty_prepare_flip_string()`, `tty_ldisc_receive_buf()`, `tty_flip_buffer_push()`, `tty_insert_flip_string_and_push_buffer()`, `tty_buffer_set_limit()`, and lower-level lifecycle helpers declared internally through `tty.h`.

Constants include `MIN_TTYB_SIZE` for small-buffer reuse, `TTYB_ALIGN_MASK` for 256-byte allocation alignment, `TTYB_DEFAULT_MEM_LIMIT` for per-port memory accounting, and `TTY_BUFFER_PAGE` for splitting large inserts to avoid high-order page allocations.

## Control Flow

Initialization starts with `tty_buffer_init()`, which initializes the mutex, sentinel, head/tail pointers, lockless free list, atomic counters, flush work item, and default memory limit.

Driver-side producers call insertion helpers. `__tty_buffer_request_room()` checks space in the current tail buffer and allocates a new aligned buffer when necessary, including switching from no-flags storage to flags storage if the inserted data needs flags. It publishes the old buffer's `commit` and `next` with release ordering.

`__tty_insert_flip_string_flags()` copies character bytes and either copies, fills, or omits flag bytes based on `mutable_flags` and whether non-normal flags are needed. `tty_prepare_flip_string()` reserves writable character space for drivers that copy data themselves.

`tty_flip_buffer_push()` commits the current tail's used bytes and queues `flush_to_ldisc()` work. `tty_insert_flip_string_and_push_buffer()` combines insertion and push while holding `port->lock`, intended for internal paths such as ptys.

The consumer work function `flush_to_ldisc()` takes the buffer mutex, stops if an exclusive user has raised `priority`, advances past fully read buffers, obtains committed byte counts with acquire ordering, calls `receive_buf()`, advances `read`, invokes `lookahead_bufs()` if the consumer accepted only part of the data, and reschedules cooperatively through `cond_resched()`.

`receive_buf()` calls `port->client_ops->receive_buf()` with character and optional flag pointers. `tty_ldisc_receive_buf()` is a helper for line discipline implementations, preferring `receive_buf2()` when available and otherwise honoring `tty->receive_room` before calling `receive_buf()`.

Flush and lifecycle paths use `tty_buffer_flush()` to discard queued receive data and optionally flush the line discipline, `tty_buffer_free_all()` to free all queued and cached buffers, and `tty_buffer_cancel_work()`/`tty_buffer_flush_work()` to control pending work.

## Dependencies

The file depends on TTY core data structures, `linux/tty_buffer.h` accessors such as `char_buf_ptr()` and `flag_buf_ptr()`, tty flip APIs, workqueues, mutexes, atomics, lockless lists, spinlocks, memory barriers, slab allocation, scheduling, lockdep, and module exports.

It uses `port->client_ops->receive_buf()` and optional `lookahead_buf()` callbacks, so correct setup by the TTY port owner is required before data is flushed.

It includes internal `tty.h` for lock subclass constants and internal declarations.

## Integration Points

Low-level serial/TTY drivers integrate by inserting received bytes through `tty_insert_flip_string*()` wrappers, reserving space with `tty_prepare_flip_string()`, and pushing data with `tty_flip_buffer_push()`.

The TTY line discipline path integrates through `tty_ldisc_receive_buf()` and through client operations installed on `tty_port`.

Exclusive access helpers integrate with operations that must call line discipline receive paths without concurrent flush work, such as paste or flush scenarios.

PTY and internal TTY paths use `tty_insert_flip_string_and_push_buffer()` to combine locked insertion and work scheduling.

Port teardown paths call `tty_buffer_cancel_work()`, `tty_buffer_flush_work()`, `tty_buffer_flush()`, and `tty_buffer_free_all()` to stop work and release memory.

## Risks

This code is concurrency- and memory-ordering-sensitive. Producer paths may run in atomic context while the consumer runs on a workqueue. The release/acquire pairs around `commit` and `next` are required so consumers see fully written data.

Memory accounting is approximate by design and the comments note actual consumption can exceed the configured threshold. Bugs in `mem_used` accounting trigger warnings or can allow unbounded buffering.

Partial consumption is subtle. If a line discipline returns less than the offered count, `lookahead_bufs()` must expose pending bytes correctly without advancing `read` too far.

Flag-buffer transitions are easy to break. A buffer that started without flags must not receive non-normal flags unless a new flagged buffer is allocated.

Exclusive locking uses `priority` plus `buf->lock`. If priority is not balanced, flushing can stall indefinitely or run concurrently with a path that expected exclusion.

Flush and free paths must not race with active producers or consumer work during teardown. Callers need to cancel or synchronize work at the right lifecycle points.

## Test/Build Signals

Build signals include successful TTY core compilation and exported symbol resolution for drivers using flip-buffer APIs.

Focused tests should cover normal insert/push delivery, flagged data delivery, mutable and constant flags, `tty_prepare_flip_string()` reservations, large writes split across buffers, small-buffer reuse, memory-limit enforcement, and zero-room behavior.

Concurrency tests should exercise IRQ-like producers racing with workqueue flushing, exclusive lock/unlock restart behavior, flush while data is queued, partial `receive_buf()` consumption with lookahead callbacks, pty use of `tty_insert_flip_string_and_push_buffer()`, and teardown with pending work.

Runtime health signals include no `mem_used` mismatch warnings from `tty_buffer_free_all()`, no lockdep reports around slave pty lock subclasses, no lost wakeups after `tty_flip_buffer_push()`, and correct line discipline receive counts under backpressure.
