# Research: sources/llvm-project/libcxxabi/src/fallback_malloc.cpp

## Purpose
`fallback_malloc.cpp` implements libc++abi allocation wrappers that first try the normal system/aligned allocator and then fall back to a tiny emergency heap if the primary allocation fails. This gives exception/runtime paths a small reserve for critical allocations when the process allocator is exhausted.

## Important APIs/Data Structures
The exported hidden APIs live in namespace `__cxxabiv1`: `__aligned_malloc_with_fallback`, `__calloc_with_fallback`, `__aligned_free_with_fallback`, and `__free_with_fallback`.

The internal fallback heap is a fixed `char heap[512]` with aligned storage. Free blocks are represented by `heap_node`, a four-byte header containing a two-byte `next_node` offset and a two-byte `len` measured in `sizeof(heap_node)` units.

`heap_offset` and `heap_size` are `unsigned short`, matching the tiny heap size and reducing header overhead. `freelist` points into the heap, and `list_end` is a sentinel one-past-the-end node pointer.

`FallbackMaxAlignType` and `RequiredAlignment` determine the alignment guarantee for returned fallback pointers. `NodesPerAlignment` is the number of `heap_node` units per required alignment boundary.

`mutexor` is an RAII lock wrapper over `std::__libcpp_mutex_t` when threads are enabled, and a no-op when `_LIBCXXABI_HAS_NO_THREADS` is set.

## Control Flow
`__aligned_malloc_with_fallback` tries platform-appropriate aligned allocation first: `std::__libcpp_aligned_alloc` on Windows and on platforms with library aligned allocation, or plain `malloc` when aligned allocation support is unavailable. Zero-size aligned requests are normalized to one byte for aligned allocation. If the primary allocation fails, it calls internal `fallback_malloc`.

`__calloc_with_fallback` tries `calloc`. On failure it allocates `count * size` from the fallback heap and zeroes the result with `memset` if successful.

`fallback_malloc` initializes the free list on first use, computes the required block length with header overhead, locks the heap, and scans the free list. For a sufficiently large block it either splits from the tail while preserving alignment or removes an exact/unsplittable block from the list. It returns the payload pointer immediately after the block header.

`fallback_free` converts the user pointer back to its `heap_node` header, locks the heap, scans for adjacent free blocks, and coalesces with a preceding or following free block when possible. If no neighbor is found, it prepends the chunk to the free list.

`__aligned_free_with_fallback` and `__free_with_fallback` check `is_fallback_ptr`; fallback pointers return to the emergency heap, while normal pointers go to the matching aligned-free or `free` path.

## Dependencies
The file includes `fallback_malloc.h` for exported declarations and `abort_message.h`, though this source does not directly call the abort-message API.

It depends on libc++ thread support through `<__thread/support.h>` and `_LIBCPP_MUTEX_INITIALIZER`, plus `std::__libcpp_mutex_lock/unlock` when threads are enabled. On ELF builds with `_LIBCXXABI_LINK_PTHREAD_LIB`, it has a pragma requesting pthread linkage.

It includes `include/aligned_alloc.h` from libc++ for `std::__libcpp_aligned_alloc` and `std::__libcpp_aligned_free`, `<__assert>` for `_LIBCXXABI_ASSERT`, and C allocation/string headers.

Preprocessor feature macros such as `_LIBCXXABI_HAS_NO_THREADS`, `_LIBCPP_HAS_LIBRARY_ALIGNED_ALLOCATION`, `_WIN32`, and `_LIBCXXABI_LINK_PTHREAD_LIB` select allocator and locking behavior.

## Integration Points
The functions are declared in `fallback_malloc.h` and used by libc++abi code that needs allocation with a reserve fallback, especially exception-handling support where allocation failure paths still need small control objects.

Normal and fallback allocations share free APIs, so callers can use the wrapper free functions without knowing whether a pointer came from the primary allocator or the emergency heap.

The fallback heap is file-local in an unnamed namespace, so all state is private to this translation unit.

## Risks
The fallback heap is only 512 bytes, so it is a last-resort allocator for very small numbers of small allocations. Larger or fragmented requests can fail even if the process continues.

`__calloc_with_fallback` computes `size * count` without an explicit overflow check before fallback allocation and zeroing. The primary `calloc` handles overflow, but the fallback path receives the product.

`fallback_free` assumes the pointer belongs to a currently allocated fallback block. Double frees, invalid fallback-range pointers, or corrupted headers can damage the freelist.

The coalescing logic returns after merging with the first adjacent block it sees. Because the freelist is not maintained in address order, a block adjacent on both sides may not fully coalesce in one call.

Alignment math is central to correctness. `getFirstAlignedNodeInHeap` and split padding must ensure that `p + 1` is always aligned to `RequiredAlignment`; the file asserts this invariant during allocation.

## Test/Build Signals
Build signals include successful compilation under threaded and no-thread configurations, with and without library aligned allocation. Platform-specific paths should be covered for Windows, POSIX/ELF pthread linkage, and targets with unusual maximum alignment.

Runtime tests should force primary allocator failure or call internal fallback behavior in an instrumented build, then verify aligned returned pointers, zero-filled fallback calloc memory, free/reuse behavior, splitting, coalescing, exhaustion returning null, and correct dispatch between fallback and normal free paths.

`DEBUG_FALLBACK_MALLOC` prints free-list operations, and `INSTRUMENT_FALLBACK_MALLOC` enables `print_free_list()` for manual heap-state inspection.
