# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.c

## Purpose
This file implements a per-GT internal GEM object pool used for temporary buffers, notably shadow batch buffers for command parsing. It caches readonly internal objects by size bucket, reuses inactive nodes, pins objects while in use, and reaps stale buffers asynchronously.

## Important APIs/data structures
The public functions are `intel_gt_get_buffer_pool`, `intel_gt_buffer_pool_mark_used`, `intel_gt_init_buffer_pool`, `intel_gt_flush_buffer_pool`, and `intel_gt_fini_buffer_pool`. The implementation uses `struct intel_gt_buffer_pool`, `struct intel_gt_buffer_pool_node`, `i915_active`, RCU list traversal, delayed work, and GEM object pin/shrinker state.

## Control flow
Initialization sets up four cache buckets and delayed work. A get request aligns the size, searches the appropriate bucket under RCU for a matching inactive node, claims it by changing `age` from nonzero to zero, removes it from the list, or creates a new readonly internal object. Marking used pins pages and hides the object from the shrinker. When active tracking retires, `pool_retire()` unpins, makes the object purgeable, puts it back in the bucket, timestamps it, and schedules reaping. Flush repeatedly frees all inactive buffers and cancels delayed work.

## Dependencies
It depends on `intel_gt_buffer_pool.h`, `intel_gt_buffer_pool_types.h`, GEM internal object helpers, `i915_active`, i915 list helpers, workqueues, RCU, and the GT's `unordered_wq`.

## Integration points
The pool is embedded in `struct intel_gt` and initialized from `intel_gt_common_init_early()`. Driver removal flushes it, and final release asserts all cache lists are empty.

## Risks
The `age == 0` sentinel separates active from cached nodes; incorrect updates can cause double reuse or leaks. RCU list removal and batched stale free require careful synchronization. Failure after `i915_active_acquire()` creation must free the node without leaving it on a list.

## Test/build signals
Build signals cover type/API compatibility. Runtime signals include no `GEM_BUG_ON` in `intel_gt_fini_buffer_pool`, no active-node reuse warnings, successful reclaim under shrinker pressure, and no delayed work remaining after flush.
