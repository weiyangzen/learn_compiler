# Research: sources/linux/include/linux/sbitmap.h

## Purpose
Defines scalable bitmaps and waitable bitmap queues used for high-concurrency tag allocation, especially where a single packed bitmap would create cacheline contention.

## Important APIs/Data Structures
Core data structures are `struct sbitmap_word`, `struct sbitmap`, `struct sbq_wait_state`, `struct sbitmap_queue`, and `struct sbq_wait`. Important APIs include `sbitmap_init_node()`, `sbitmap_free()`, `sbitmap_resize()`, `sbitmap_get()`, `sbitmap_put()`, `sbitmap_for_each_set()`, `sbitmap_weight()`, `sbitmap_queue_init_node()`, `sbitmap_queue_get()`, `sbitmap_queue_get_shallow()`, `sbitmap_queue_clear()`, `sbitmap_queue_clear_batch()`, `sbitmap_prepare_to_wait()`, and `sbitmap_finish_wait()`.

## Control Flow
Allocation maps a global bit number through `SB_NR_TO_INDEX()` and `SB_NR_TO_BIT()` into a cacheline-spread word. `sbitmap_get()` sets a bit with acquire semantics; release is deferred through `sbitmap_deferred_clear_bit()` into the word `cleared` mask, with later users reconciling cleared bits into `word`. The queue wrapper temporarily disables preemption in `sbitmap_queue_get()`, tracks CPU-local allocation hints, batches completions through `completion_cnt`, and rotates waiters across `SBQ_WAIT_QUEUES` via `sbq_wait_ptr()` and `wake_index`.

## Dependencies
Depends on atomic operations, bitops, percpu storage, raw spinlocks, wait queues, slab/kvfree allocation, SMP helpers, and `seq_file` for debug dumps. It integrates with generic scheduler sleep state through wait queue entries created by `DEFINE_SBQ_WAIT()`.

## Integration Points
Consumers can use plain `sbitmap` for scalable resource IDs or `sbitmap_queue` when exhaustion should sleep and later wake. Block-layer tag maps are the natural integration point: allocated tags are returned as bit numbers and must be cleared with the CPU reported by `sbitmap_queue_get()`.

## Risks
Incorrect shallow-depth configuration can miss wakeups; the header explicitly requires `sbitmap_queue_min_shallow_depth()` when shallow allocation is used. Forgetting to clear allocated bits leaks capacity. Misusing deferred clears or ignoring preemption constraints around low-level getters can break wake batching or per-CPU hints.

## Test/Build Signals
Build signals are compile coverage of inline bit arithmetic and config-dependent allocation paths. Runtime signals are tag exhaustion/reuse tests, wait/wake stress, debug output from `sbitmap_show()`/`sbitmap_queue_show()`, and lockdep coverage for wait queue pairing.
