# Research: sources/linux/kernel/bpf/bpf_lru_list.c

## Purpose

This file implements the LRU node allocator used by BPF hash-map style storage. It maintains active, inactive, and free lists, supports both a common global LRU with per-CPU local caches and fully per-CPU LRUs, and coordinates eviction by calling a caller-provided hash-table deletion callback before reusing an element.

## Important APIs/Data Structures

- `bpf_lru_init()` allocates and initializes either `struct bpf_common_lru` local lists plus a shared `struct bpf_lru_list`, or per-CPU `struct bpf_lru_list` instances.
- `bpf_lru_populate()` seeds the free lists with `struct bpf_lru_node` objects embedded in caller-owned element storage.
- `bpf_lru_pop_free()` returns a reusable node for a new hash value, evicting an existing entry through `lru->del_from_htab` if needed.
- `bpf_lru_push_free()` returns a node to the appropriate free list after external deletion.
- Internal helpers manipulate `struct bpf_lru_list`, `struct bpf_lru_locallist`, and `struct bpf_lru_node` state, including `node->type`, `node->ref`, `node->cpu`, and the hash stored at `lru->hash_offset`.

## Control Flow

- Initialization selects common or per-CPU mode. Common mode allocates per-CPU `bpf_lru_locallist` objects, initializes each CPU's free and pending local lists, and initializes one shared active/inactive/free LRU list. Per-CPU mode allocates one independent LRU list per possible CPU.
- Population walks the caller's element buffer and adds each embedded node to a free list. Common mode initially puts all nodes on the shared free list and computes a local free target. Per-CPU mode distributes nodes across possible CPUs.
- Common-mode allocation first tries the current CPU local free list. If empty, it locks the shared LRU, flushes local pending nodes into active or inactive lists, rotates active/inactive lists, pulls free nodes locally, and shrinks inactive entries if necessary.
- If common-mode allocation still fails, it round-robin steals from local free and pending lists across CPUs. Stolen nodes are moved to the current CPU pending list and assigned the requested hash.
- Per-CPU allocation locks the current CPU LRU, rotates lists, shrinks inactive entries if no free node exists, writes the requested hash into the node, clears the reference bit, and moves it to inactive.
- Eviction prefers inactive nodes with a clear reference bit. If none can be deleted, the shrink path forcefully scans inactive first, then active, still requiring `del_from_htab` to accept deletion.

## Dependencies

- Kernel list, per-CPU, cpumask, and raw spinlock primitives provide the storage and concurrency foundation.
- The file depends on declarations in `bpf_lru_list.h` for node/list structures, list type constants, and public API prototypes.
- `lru->del_from_htab` is an external callback supplied by the owning hash-table implementation. It is the gate that removes an old element from the hash table before the LRU can recycle its node.
- Hash assignment depends on `lru->hash_offset`, which assumes the embedding element layout has a writable `u32` hash field at that offset from the node pointer.

## Integration Points

- The public functions are used by BPF map implementations that embed `struct bpf_lru_node` inside map values or elements and need bounded reuse under memory pressure.
- `bpf_lru_node_set_ref()` from the header is the companion fast path for map lookups or accesses; this file consumes that reference bit during active/inactive rotation.
- Common mode trades a shared global LRU for per-CPU local free/pending lists to reduce contention while still allowing cross-CPU stealing.
- Per-CPU mode integrates with map designs that want CPU-local eviction domains and no shared LRU list.

## Risks

- Locking is split between local-list locks and LRU-list locks. Moving a node through the wrong path or with a stale `node->type` can corrupt list membership; many helpers guard this with `WARN_ON_ONCE`.
- The reference bit is approximate and intentionally cleared during list moves. Code that treats it as a strict lifetime guarantee would be wrong.
- `next_inactive_rotation` must be adjusted when its candidate node moves. Missing that update can make future inactive scans use an invalid list pointer.
- The hash write through `hash_offset` is layout-sensitive and untyped. Incorrect offsets from the owner can overwrite unrelated element data.
- Eviction relies on `del_from_htab` succeeding. If the hash-table side refuses deletion for many scanned nodes, allocation can fail even when LRU lists are non-empty.

## Test/Build Signals

- Build signal: successful compilation requires the header structure layout, raw spinlock APIs, per-CPU allocation helpers, and list macros to match the kernel configuration.
- Functional signal: LRU hash-map insertion under capacity pressure should recycle nodes without list corruption and should preserve per-CPU behavior for percpu LRUs.
- Concurrency signal: stress with concurrent lookup reference marking, insertion, deletion, and CPU stealing should not trigger the `WARN_ON_ONCE` type checks.
- Eviction signal: tests should cover referenced active entries, unreferenced inactive entries, force-shrink fallback, and `del_from_htab` failure cases.
