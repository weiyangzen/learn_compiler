# Research: sources/linux/kernel/bpf/bpf_lru_list.h

## Purpose

This header defines the data structures and public API for the BPF LRU list implementation. It describes the active/inactive/free list model, per-CPU local list state, the top-level `struct bpf_lru`, and the functions used by map code to initialize, populate, allocate from, return to, and destroy an LRU pool.

## Important APIs/Data Structures

- `enum bpf_lru_list_type` defines global list states `BPF_LRU_LIST_T_ACTIVE`, `BPF_LRU_LIST_T_INACTIVE`, and `BPF_LRU_LIST_T_FREE`, plus local states `BPF_LRU_LOCAL_LIST_T_FREE` and `BPF_LRU_LOCAL_LIST_T_PENDING`.
- `struct bpf_lru_node` is the embeddable node with a `list_head`, owning `cpu`, `type`, and approximate `ref` bit.
- `struct bpf_lru_list` owns the global or per-CPU active/inactive/free lists, active/inactive counts, the inactive rotation cursor, and a cacheline-aligned raw spinlock.
- `struct bpf_lru_locallist` is the common-LRU per-CPU cache with local free and pending lists, a `next_steal` CPU cursor, and a raw spinlock.
- `struct bpf_lru` selects either `common_lru` or `percpu_lru`, stores the deletion callback, callback argument, hash offset, scan parameters, and mode flag.
- `bpf_lru_node_set_ref()` is the inline fast path for marking a node recently referenced.

## Control Flow

- Owners call `bpf_lru_init()` with mode, hash-field offset, deletion callback, and callback argument before adding elements.
- Owners call `bpf_lru_populate()` with a backing buffer, embedded-node offset, element size, and element count to put all nodes on initial free lists.
- Runtime allocation goes through `bpf_lru_pop_free()`, passing the hash that should be stored into the selected node before it becomes pending or inactive.
- Runtime release goes through `bpf_lru_push_free()`, which moves a node back to a free state according to the LRU mode and current node state.
- Teardown calls `bpf_lru_destroy()` to free per-CPU allocations. The element backing storage remains owner-managed.

## Dependencies

- The header uses kernel cacheline, list, and spinlock type definitions from `<linux/cache.h>`, `<linux/list.h>`, and `<linux/spinlock_types.h>`.
- It depends on `READ_ONCE` and `WRITE_ONCE` being available through included kernel headers for safe approximate reference-bit updates.
- The deletion callback type `del_from_htab_func` couples the generic LRU machinery to a hash-table owner that can remove a node's containing element before reuse.

## Integration Points

- BPF hash-map implementations embed `struct bpf_lru_node` in their elements and use this API as their bounded free-list and eviction backend.
- `hash_offset` links the LRU node to an owner-specific hash field in the same allocation, allowing the LRU code to assign the incoming hash without knowing the full element type.
- `bpf_lru_node_set_ref()` is intended for hot lookup/access paths and is deliberately small enough to inline.
- The `percpu` flag exposes two policies through one API: common global replacement with local caches, or per-CPU replacement domains.

## Risks

- The type constants split global and local list states by numeric offset. Any future change must preserve the assumptions behind `BPF_LOCAL_LIST_T_OFFSET` and the list-array sizes.
- `counts` only covers active and inactive states. Code must not assume free or local states are counted there.
- `struct bpf_lru` stores mode-specific data in a union. Calling the wrong mode path after initialization would interpret unrelated memory.
- The reference bit is a single-byte approximate marker, not a lock or refcount. It should only guide replacement policy.
- The callback and offset fields are trusted by the implementation; invalid owner inputs can cause failed eviction or memory corruption.

## Test/Build Signals

- Build signal: any consumer must include this header and satisfy the callback signature and embedded-node layout expected by `bpf_lru_populate()`.
- ABI-like signal inside the kernel tree: changes to structure fields or list type values must be coordinated with `bpf_lru_list.c` and map implementations that embed `struct bpf_lru_node`.
- Functional signal: tests should mark nodes with `bpf_lru_node_set_ref()`, then verify active/inactive rotation and eviction behavior through the C implementation.
- Configuration signal: per-CPU allocation and raw spinlock use must compile in SMP and non-SMP configurations.
