# Research: sources/gcc/libobjc/sarray.c

## Purpose
This file implements sparse arrays used as Objective-C dispatch tables. The design favors reader-safe lookup, lazy allocation, and lazy copy-on-write so method dispatch tables can scale with selector IDs without densely allocating every slot.

## Important APIs/Data Structures
- Global counters and stats:
  - `nbuckets`, `nindices`, `narrays`, `idxsize`
- Deferred-free state:
  - `static void *first_free_data`
- Public or externally used functions:
  - `sarray_remove_garbage`
  - `sarray_at_put`
  - `sarray_at_put_safe`
  - `sarray_new`
  - `sarray_realloc`
  - `sarray_free`
  - `sarray_lazy_copy`
- Core structures come from `objc-private/sarray.h`:
  - `struct sarray`
  - `struct sbucket`
  - optionally `struct sindex` under `OBJC_SPARSE3`
- Each array/bucket/index carries a version field used to detect when a shared structure must be lazily copied before mutation.

## Control Flow
- `sarray_remove_garbage` drains a deferred-free linked list while holding `__objc_runtime_mutex`.
- `sarray_free_garbage` either frees immediately when only one runtime thread is alive or pushes blocks onto the deferred-free list for later safe reclamation.
- `sarray_at_put`:
  - decodes selector/index offsets
  - range-checks against `array->capacity`
  - locates the target bucket/index
  - returns early if the existing element already matches
  - lazily allocates or clones shared index/bucket nodes when version mismatches show copy-on-write is needed
  - stores the element
- `sarray_at_put_safe` grows the array first when needed, then delegates to `sarray_at_put`.
- `sarray_new` allocates the core sparse array, empty bucket, optional empty index, fills all slots with a default element, initializes refcount/version fields, and updates global stats.
- `sarray_realloc` grows the top-level index/bucket table by allocating a new table, copying live entries, filling new slots with empty nodes, swapping the pointer, and deferring old-table reclamation.
- `sarray_free` decrements refcount, frees owned buckets/indices whose version matches the array generation, releases inherited source arrays via `is_copy_of`, and finally frees the array core.
- `sarray_lazy_copy` creates a shallow structural clone with incremented version, shared empty nodes, copied top-level pointer table, and a back-reference to the original array.

## Dependencies
- Includes:
  - `objc-private/sarray.h`
  - `objc/runtime.h` for memory helpers
  - `objc/thr.h` and `objc-private/runtime.h` for locking and thread counters
  - `objc-private/module-abi-8.h`
  - `<stdio.h>`, `<string.h>`, `<assert.h>`
- Depends on global runtime state:
  - `__objc_runtime_mutex`
  - `__objc_runtime_threads_alive`
- Used heavily by selector and message-dispatch code.

## Integration Points
- `selector.c` grows the uninstalled dispatch table and selector maps using `sarray_at_put_safe` and `sarray_realloc`.
- `sendmsg.c` uses sparse arrays as live dispatch tables and relies on `sarray_lazy_copy` for inheritance and update propagation.
- Runtime debug/stat reporting reads the global counters maintained here.

## Risks
- Memory reclamation behavior depends on accurate thread-count bookkeeping; incorrect `__objc_runtime_threads_alive` updates can cause premature frees or garbage accumulation.
- The implementation mixes lock-free reader assumptions with versioned copy-on-write, which is subtle and hard to change safely.
- Refcount and version invariants are enforced with assertions, so malformed usage can crash debug builds.
- Build-time shape changes (`OBJC_SPARSE2` vs `OBJC_SPARSE3`, `PRECOMPUTE_SELECTORS`) materially alter indexing logic and should be tested separately.

## Test/Build Signals
- The file exposes explicit tuning/build variants (`OBJC_SPARSE2`, `OBJC_SPARSE3`, `PRECOMPUTE_SELECTORS`) that should each have dispatch-table regression coverage.
- Statistics counters and `__objc_print_dtable_stats` consumers provide sanity signals for memory usage during runtime tests.
- Concurrency-sensitive paths around deferred frees and lazy copies are the highest-value test targets.
