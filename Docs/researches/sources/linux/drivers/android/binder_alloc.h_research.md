# Research: sources/linux/drivers/android/binder_alloc.h

## Purpose
This header defines the Binder allocator’s public data model and API surface. It describes per-buffer and per-process allocator bookkeeping, page-reclaim metadata, and the functions that higher Binder layers use to allocate, free, inspect, and copy transaction buffers.

## Important APIs/Data Structures
- `struct binder_buffer`: metadata for a transaction buffer, including free/allocated state, clear-on-free behavior, async and spam-suspect flags, associated transaction/node pointers, buffer sizing fields, user-visible base address, and creator pid attribution.
- `struct binder_shrinker_mdata`: per-page metadata hung off `page_private()` so Binder pages can participate in a `list_lru`.
- `struct binder_alloc`: allocator state for one Binder process, including mapping base, buffer lists and rb-trees, installed pages array, async free space accounting, LRU handle, pid, high watermark, and mapped/oneway-spam flags.
- Inline helpers: `page_to_lru`, `binder_alloc_get_free_async_space`.
- Public APIs: initialization, shrinker setup/teardown, mmap/close/release, buffer allocate/free, buffer copy helpers, and debug printers.

## Control Flow
The header itself contains minimal runtime flow, but it establishes the allocator lifecycle: initialize with `binder_alloc_init()`, map user-visible VA through `binder_alloc_mmap_handler()`, allocate transaction buffers via `binder_alloc_new_buf()`, release them with `binder_alloc_prepare_to_free()` plus `binder_alloc_free_buf()`, and tear down with `binder_alloc_vma_close()` plus `binder_alloc_deferred_release()`. Copy helpers are expected to be used only while the target buffer remains kernel-owned or otherwise safe to access.

## Dependencies
- Linux rb-tree, list, MM, LRU, slab, and vmalloc headers.
- UAPI Binder types from `<uapi/linux/android/binder.h>`.
- Forward declaration of `struct binder_transaction` to link allocator buffers back to in-flight transactions.

## Integration Points
- Included by Binder core internals through `binder_internal.h` and directly by allocator tests.
- The `binder_buffer.transaction` and `binder_buffer.target_node` pointers connect allocator bookkeeping to transaction lifetime and node ownership.
- KUnit-only declarations expose allocator internals for `binder_alloc_kunit.c`.

## Risks
- This header codifies the allocator ABI inside the driver; field ordering and semantics are shared across allocator, transaction, tracing, and tests, so seemingly small changes propagate widely.
- The mixed flag bitfields in `binder_buffer` concentrate several state machines in one structure, which raises the chance of invalid combinations if callers are careless.

## Test/Build Signals
- `IS_ENABLED(CONFIG_KUNIT)` gates extra declarations used by Binder allocator tests.
- The presence of KUnit-visible prototypes signals that allocator internals are intended to be exercised directly in test builds.
