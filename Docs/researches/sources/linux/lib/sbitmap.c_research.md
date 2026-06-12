# Research: sources/linux/lib/sbitmap.c

## Purpose
This file implements scalable bitmap allocation and `sbitmap_queue`, a wait-queue-aware tag allocator used by high-concurrency subsystems. It supports per-CPU allocation hints, optional round-robin allocation, shallow-depth allocation, deferred clear batching, queue wakeups, and debug output.

## Important APIs/Data Structures
Core structures are `struct sbitmap`, `struct sbitmap_word`, `struct sbitmap_queue`, `struct sbq_wait_state`, and `struct sbq_wait`. Exported APIs include `sbitmap_init_node()`, `sbitmap_resize()`, `sbitmap_get()`, `sbitmap_any_bit_set()`, `sbitmap_weight()`, show helpers, `sbitmap_queue_init_node()`, queue get/resize/wake/clear helpers, and wait-queue add/prepare/finish helpers.

## Control Flow
Initialization computes bits per word and map count, optionally allocates per-CPU hints, allocates the word map, and initializes swap locks. Allocation reads a per-CPU hint, searches for a zero bit with atomic test-and-set, and updates the hint. If a word looks full, `sbitmap_deferred_clear()` moves batched clears from `cleared` into `word` under `swap_lock` and retries when useful. Queue initialization wraps an `sbitmap`, creates several wait queues, and calculates wake batching. Clear paths publish memory ordering, defer or batch bit clearing, update CPU hints, and wake waiters when completion counts reach `wake_batch`.

## Dependencies
The file depends on scheduler/waitqueue primitives, random numbers for initial hints, percpu allocation, seq_file output, atomics, raw spinlocks, memory barriers, and helpers/macros from `<linux/sbitmap.h>`.

## Integration Points
`sbitmap_queue` is a reusable allocator for finite tags or resources where waiters sleep until a bit is freed. Show functions integrate with seq_file diagnostics. Shallow allocation allows higher-priority users to reserve effective capacity by limiting lower-priority users to a subset of the depth.

## Risks
Memory ordering is central: clear paths pair barriers with allocation and waitqueue state changes to avoid resource reuse races. Deferred clears mean `word` alone does not represent live allocation state; callers and diagnostics must account for `cleared`. Resizing adjusts depth/map count but assumes existing allocation/free discipline. Batch get only works for non-round-robin maps and must handle masks carefully across word boundaries.

## Test/Build Signals
No standalone test is listed in this work item. Build signals are exported symbol users and header compatibility. Runtime diagnostics are available through `sbitmap_show()`, `sbitmap_bitmap_show()`, and `sbitmap_queue_show()` seq output.

