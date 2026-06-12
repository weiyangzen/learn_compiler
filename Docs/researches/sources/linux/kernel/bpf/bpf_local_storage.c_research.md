# Research: sources/linux/kernel/bpf/bpf_local_storage.c

## Purpose
`bpf_local_storage.c` implements the generic engine for BPF local storage maps attached to kernel-owned objects such as sockets, tasks, cgroups, and inodes. It manages per-owner storage lists, per-map hash buckets, element allocation, update/delete semantics, memory charging hooks, cache indices, and teardown races.

## Important APIs/Data Structures
- `struct bpf_local_storage_map`, `struct bpf_local_storage`, `struct bpf_local_storage_elem`, and `struct bpf_local_storage_data` are manipulated through `linux/bpf_local_storage.h`.
- Allocation/free: `bpf_selem_alloc()`, `bpf_selem_free()`, `bpf_local_storage_alloc()`, `bpf_local_storage_map_alloc()`, and `bpf_local_storage_map_free()`.
- Link/unlink: `bpf_selem_link_storage_nolock()`, `bpf_selem_link_map()`, `bpf_selem_unlink()`, `bpf_selem_unlink_nofail()`, and storage/map unlink helpers.
- Update/lookup support: `bpf_local_storage_update()`, `__bpf_local_storage_insert_cache()`, and externally declared lookup helpers.
- Validation and accounting: `bpf_local_storage_map_alloc_check()`, `bpf_local_storage_map_check_btf()`, `bpf_local_storage_map_mem_usage()`, `mem_charge()`, and `mem_uncharge()`.
- Cache index management: `bpf_local_storage_cache_idx_get()` and `bpf_local_storage_cache_idx_free()`.

## Control Flow
Map allocation validates local-storage attributes, allocates a storage map with per-CPU-count-sized bucket array, initializes bucket locks, computes element size, and assigns a cache index. Updating an owner first finds existing storage; if none exists, it allocates the first element and storage, links the element into the storage and map bucket, then publishes the storage pointer to the owner with `cmpxchg()`. Updates to existing storage allocate a new element, lock local storage and bucket, link the new element, and unlink/free the old one if present. Deletes unlink from the map first and then from owner storage.

Owner destruction and map destruction can race. `bpf_selem_unlink_nofail()` handles these paths with best-effort raw resource spinlocks, state bits, RCU pointer clearing, and delayed freeing only after both sides have observed an element. Map free waits for RCU and Tasks Trace barriers before freeing buckets and the map.

## Dependencies
- BPF map core, BTF record field cleanup, local-storage owner callbacks in map ops, RCU and RCU Tasks Trace, raw resource spinlocks, hlist, hash helpers, and per-owner memory charge/uncharge hooks.
- Owner-specific wrappers such as socket/task/cgroup/inode storage provide `map_owner_storage_ptr` and optional charging hooks.

## Integration Points
- Built with `CONFIG_BPF_SYSCALL` and used by task/cgroup/inode/socket storage maps.
- Owner-specific files call `bpf_local_storage_update()`, `bpf_selem_unlink()`, `bpf_local_storage_destroy()`, and map allocation/free helpers.
- Cache index support accelerates `bpf_local_storage_lookup()` for multiple local-storage maps.

## Risks
- This is concurrency-heavy code with owner teardown, map teardown, program update/delete, and RCU readers racing.
- Raw resource spinlock failures have documented leak-risk paths; warnings indicate rare but accepted failure modes.
- Memory charge/uncharge must match element and storage lifetime exactly.
- The inspected snapshot shows duplicate unlock and duplicate comment text in a few places, which should be checked in compilation/review.

## Test/Build Signals
- Tests should cover create validation, BTF validation, first insert races, update replace, `BPF_EXIST`/`BPF_NOEXIST`/`BPF_F_LOCK`, delete, owner destruction racing map free, cache behavior, and memory accounting.
- Build coverage should include all owner-specific storage wrappers that call this generic layer.
