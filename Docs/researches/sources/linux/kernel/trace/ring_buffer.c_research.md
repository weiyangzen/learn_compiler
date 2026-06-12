# Research: sources/linux/kernel/trace/ring_buffer.c

## Purpose
`ring_buffer.c` implements the generic per-CPU tracing ring buffer used by the kernel tracing subsystem. It provides lockless writer-side reservation and commit, reader-page swapping, overwrite/drop accounting, wait and poll integration, resizing, persistent and remote buffer support, user-space mmap support, and optional startup self-tests.

## Important APIs/Data Structures
- `struct trace_buffer` is the top-level buffer with flags, CPU mask, per-CPU buffer array, clock function, resize mutex, wait queues, optional remote descriptor, and persistent-memory metadata.
- `struct ring_buffer_per_cpu` holds one CPU's page ring, reader page, head/tail/commit pages, counters, timestamps, locks, mapping state, and remote metadata.
- `struct buffer_page` wraps one `buffer_data_page` and stores list links, write/read indexes, entry counts, IDs, and allocation ownership.
- `struct ring_buffer_event` records event type, timestamp delta, length, and payload.
- `struct ring_buffer_iter` supports non-consuming iteration over one CPU buffer.
- Allocation APIs: `__ring_buffer_alloc()`, `__ring_buffer_alloc_range()`, `__ring_buffer_alloc_remote()`, and `ring_buffer_free()`.
- Write APIs: `ring_buffer_lock_reserve()`, `ring_buffer_unlock_commit()`, `ring_buffer_discard_commit()`, `ring_buffer_write()`, and nesting helpers.
- Read APIs: `ring_buffer_peek()`, `ring_buffer_consume()`, `ring_buffer_read_start()`, `ring_buffer_iter_peek()`, `ring_buffer_iter_advance()`, `ring_buffer_read_finish()`, and page extraction helpers.
- Control and query APIs include resize, reset, empty checks, counters, timestamps, sub-buffer order, mmap, remote polling, and waiter notification.

## Control Flow
Allocation creates a `trace_buffer`, chooses sub-buffer sizing, allocates an array of per-CPU buffers, creates the current CPU's buffer first, and registers a CPU-hotplug callback so future CPUs receive buffers lazily. Per-CPU allocation creates a private reader page plus a circular list of buffer pages. Normal buffers allocate pages, persistent range buffers map pages from a fixed memory range and validate boot metadata, and remote buffers bind to externally supplied page descriptors.

Writers disable preemption, validate global and per-CPU recording state, reject oversized events, enter recursion protection, and call `rb_reserve_next_event()`. The reservation path computes event length and timestamp requirements, updates the tail page's write counter atomically, handles page wrap through `rb_move_tail()`, optionally advances the head in overwrite mode, writes event metadata, and increments byte and entry counters. Commit advances commit indexes in nesting order, wakes waiters through irq-work, clears recursion state, and re-enables preemption.

Readers use a private reader page model. When the reader page is exhausted, `rb_get_reader_page()` swaps it with the current head page under reader locking while coordinating with writer head-page updates encoded in low bits of list pointers. `ring_buffer_peek()` returns the next data event without consuming it, `ring_buffer_consume()` advances after peeking, iterators copy events for non-consuming traversal, and `ring_buffer_read_page()` either copies partial data or swaps a whole page out for bulk reads.

Resize and sub-buffer order changes disable recording or per-CPU resizing where needed, allocate replacement pages before tearing down old pages, update page-ring links under locks, and validate page linkage when safe. Mapping support assigns stable sub-buffer IDs, exposes a meta page plus sub-buffer pages through `vm_insert_pages()`, and prevents resize while user mappings exist. Remote mode reads meta pages from a remote writer and asks callbacks to swap/reset reader pages.

## Dependencies
- Public ring buffer and event types from `linux/ring_buffer.h` and `linux/ring_buffer_types.h`.
- Tracing clocks, trace recursion tracking, trace event format helpers, and `trace_seq`.
- CPU hotplug, per-CPU allocation, cpumasks, local/local64 atomics, raw and arch spinlocks, mutexes, RCU synchronization, irq-work, wait queues, poll, vm mapping, cache flush, panic notifier, and memory allocation APIs.
- Architecture hooks from `asm/ring_buffer.h`, `asm/local.h`, and `asm/local64.h`.
- Optional features are gated by configs such as ring-buffer startup tests, validation of time deltas, swapping, MMU mapping, unstable sched clock, and remote/persistent buffer paths.

## Integration Points
- Core tracing code allocates buffers, writes trace events, reads trace output, waits for data, resizes tracing buffers, and maps per-CPU buffers to user space through these APIs.
- Tracefs readers use wait/poll helpers and page extraction to stream data efficiently.
- Remote tracing uses `__ring_buffer_alloc_remote()` and `ring_buffer_poll_remote()` to consume buffers written by another producer.
- Persistent boot buffers use fixed memory ranges and panic notifiers to preserve and flush trace data across reboot.
- CPU hotplug calls `trace_rb_cpu_prepare()` to allocate buffers for CPUs that become available after initial allocation.
- Startup self-tests under `CONFIG_RING_BUFFER_STARTUP_TEST` create stress writer threads and IPI-based nested writes.

## Risks
- The page-ring algorithm relies on precise ordering, cmpxchg, low-bit list-head flags, and local atomic counters; small changes can corrupt reader/writer synchronization.
- Timestamp handling must account for nested writers, interrupts, absolute timestamp truncation to 59 bits, clock rollback, and optional validation.
- Mapped, persistent, and remote buffers have stricter lifetime and resize rules; violating `mapped`, `resize_disabled`, or remote read-only assumptions can expose stale or invalid pages.
- NMI access is constrained by architecture support for NMI-safe cmpxchg and atomic64 behavior.
- Waiter wakeups intentionally tolerate races and spurious wakeups to avoid fast-path barriers; consumers must recheck buffer state.
- Reset and resize require recording to be disabled and commits to drain through `synchronize_rcu()`.

## Test/Build Signals
- Build signals include successful compilation across optional configs for validation, startup tests, mmap, remote buffers, and swap support.
- `CONFIG_RING_BUFFER_STARTUP_TEST` runs a late-init hammer test and reports `Ring buffer PASSED!` when event counts and payloads match.
- Runtime warnings from `RB_WARN_ON()`, timestamp validation, page-link checks, or remote metadata validation indicate ring corruption or API misuse.
- Functional tests should cover reserve/commit, write/discard, consuming and non-consuming reads, page reads, resize, reset, poll/wait wakeups, mmap reader advancement, and remote polling.
