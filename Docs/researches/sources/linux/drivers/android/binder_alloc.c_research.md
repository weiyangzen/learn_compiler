# Research: sources/linux/drivers/android/binder_alloc.c

## Purpose
This C file implements Binder’s per-process shared-memory allocator. It manages the address space established by `mmap()`, splits and merges binder buffers, installs backing pages on demand, tracks free pages in an LRU for reclaim, validates buffer access, and exposes copy helpers used by higher Binder layers.

## Important APIs/Data Structures
- Global state: `binder_freelist` (`list_lru`), `binder_alloc_mmap_lock`, and debug-mask module parameter.
- Core structures from `binder_alloc.h`: `binder_alloc`, `binder_buffer`, and `binder_shrinker_mdata`.
- Allocation APIs: `binder_alloc_init`, `binder_alloc_mmap_handler`, `binder_alloc_new_buf`, `binder_alloc_prepare_to_free`, `binder_alloc_free_buf`, `binder_alloc_deferred_release`.
- Reclaim/inspection APIs: `binder_alloc_free_page`, `binder_alloc_shrinker_init`, `binder_alloc_shrinker_exit`, `binder_alloc_print_allocated`, `binder_alloc_print_pages`, `binder_alloc_get_allocated_count`.
- Copy helpers: `binder_alloc_copy_user_to_buffer`, `binder_alloc_copy_to_buffer`, `binder_alloc_copy_from_buffer`.

## Control Flow
`binder_alloc_mmap_handler()` initializes an allocator for one user mapping, caps the visible buffer region at 4 MiB, allocates the page pointer array, seeds a single free buffer spanning the whole mapping, initializes async free space to half the mapping, and marks the allocator as mapped. `binder_alloc_new_buf()` validates and sanitizes requested sizes, preallocates a metadata node, finds a best-fit free buffer in the size-sorted rb-tree, optionally splits it, removes overlapping pages from the LRU, updates async accounting, and installs any required backing pages through `binder_install_buffer_pages()`.

Freeing is two-phase. `binder_alloc_prepare_to_free()` validates a userspace pointer and clears `allow_user_free`. Later `binder_alloc_free_buf()` optionally zeroes the buffer, merges adjacent free ranges, returns pages to the freelist when fully unused, and restores async free space. Under memory pressure, `binder_alloc_free_page()` acts as the shrinker callback: it acquires the owning mm and allocator lock, confirms the mapping is still valid, unmaps the page from both kernel/user views, drops it from the LRU, and frees the page. Data copy helpers all gate access through `check_buffer()` to reject out-of-range, misaligned, or unexpectedly user-freeable buffers.

## Dependencies
- Linux MM, VMA, page, LRU, shrinker, rb-tree, and usercopy infrastructure.
- Binder tracepoints from `binder_trace.h`.
- Types and metadata declarations from `binder_alloc.h`.
- KUnit visibility/export macros for tests.

## Integration Points
- Used by Binder process and transaction code to allocate per-transaction payload buffers and translate user memory into them.
- Exposes shrinker integration to the VM for reclaiming idle Binder pages.
- KUnit tests in `tests/binder_alloc_kunit.c` exercise allocation/free/LRU behavior directly.

## Risks
- The allocator mixes address-space metadata, page installation, and reclamation across several locks and mm/VMA lifetime checks; race handling around `mapped`, `mmget_not_zero()`, and VMA lookup is critical.
- Buffer splitting/merging and async-space accounting are easy places for leaks or fragmentation bugs.
- Copy helpers trust higher layers to pass active, non-user-freeable buffers; misuse can turn into stale-page or data corruption problems.

## Test/Build Signals
- `EXPORT_SYMBOL_IF_KUNIT` and `VISIBLE_IF_KUNIT` mark multiple allocator internals as test-visible.
- `tests/binder_alloc_kunit.c` provides direct KUnit coverage for buffer allocation, freeing, and page-LRU transitions.
- Trace events around page-range updates and LRU operations provide runtime diagnostics.
