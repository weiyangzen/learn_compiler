# Research: sources/gcc/libgomp/simple-allocator.c

## Purpose
This file implements a lightweight pool allocator used by libgomp plugins for managed or pinned memory. Its main design constraint is to keep allocator metadata outside the managed/pinned region itself so metadata accesses do not migrate managed pages or waste scarce pinned memory.

## Important APIs/Data Structures
- `struct gomp_simple_alloc_context`: allocator state containing two splay trees, `allocations` and `free_space`, plus a mutex.
- `struct simple_alloc_splay_tree_key_s`: key describing an address range by `base` and `size`.
- Public allocator API:
  - `gomp_simple_alloc_init_context`
  - `gomp_simple_alloc_register_memory`
  - `gomp_simple_alloc`
  - `gomp_simple_free`
  - `gomp_simple_realloc`
- `ALIGN`: rounds sizes to 128-byte granularity for GPU cache-line alignment.
- Prefixed `simple_alloc_*` splay-tree instantiation, generated from `splay-tree.h`.

## Control Flow
- `gomp_simple_alloc_init_context` allocates a zeroed context.
- `gomp_simple_alloc_register_memory` inserts an externally supplied memory region into the `free_space` tree and immediately attempts to coalesce adjacent regions.
- `simple_alloc_coalesce_free_space` assumes the newly inserted node is at the tree root and merges with immediate predecessor/successor free regions if they are contiguous.
- `gomp_simple_alloc` aligns the request, locks the context, lazily scans `free_space` for the first sufficiently large block, inserts a matching record into `allocations`, and either shrinks or removes the consumed free block.
- `gomp_simple_free` looks up the allocation by base address, moves the node back from `allocations` to `free_space`, then coalesces.
- `gomp_simple_realloc` handles three cases:
  - same size: no-op
  - shrink: create a new free fragment after the retained prefix and coalesce
  - grow: try in-place extension using a directly adjacent free block; otherwise unlock, allocate a new block, copy the old contents, and free the original block
- At the end of the file the generic splay-tree implementation is included inline with `gomp_fatal` remapped to `GOMP_PLUGIN_fatal` so plugin builds link correctly.

## Dependencies
- `libgomp.h` for mutexes and plugin-fatal helpers.
- `string.h` for `memcpy`.
- The shared `splay-tree` template, instantiated twice: declarations at the top and implementation at the bottom.
- Standard heap allocation (`malloc`, `calloc`, `free`) for side metadata nodes and contexts.

## Integration Points
- Intended to be used by device plugins or OS-specific pinned-memory allocators that own the backing pool and register it with this allocator.
- Uses `GOMP_PLUGIN_fatal` for invalid free/realloc, matching plugin error-handling conventions.
- The allocator's address-order splay tree is independent of the actual memory resource, so it can sit on top of CUDA managed memory, page-locked memory, or other plugin-provided regions.

## Risks
- `simple_alloc_coalesce_free_space` relies on the inserted node being at the root after splaying; changes to tree semantics would break coalescing.
- Metadata allocation failures are not explicitly handled, so `malloc` returning `NULL` would cause undefined behavior.
- `gomp_simple_realloc` unlocks before performing allocate-copy-free relocation, which avoids deadlock but allows allocator state to change underneath; correctness depends on using the copied `found->size` immediately and not reusing stale tree links.
- Invalid base addresses trigger `GOMP_PLUGIN_fatal`, making misuse process-fatal instead of recoverable.

## Test/Build Signals
- The file is self-contained enough that compile success is a strong signal for the splay-tree instantiation and plugin-linkage remapping.
- There are no embedded tests; practical validation comes from allocation/free/realloc behavior in plugin memory-management paths.
- The explicit 128-byte alignment and coalescing logic are key runtime signals to verify under allocator stress tests.
