# Research: sources/linux/kernel/bpf/arraymap.c

## Purpose
`arraymap.c` implements multiple array-backed BPF map families: normal arrays, percpu arrays, program arrays for tail calls, perf event arrays, cgroup arrays, and array-of-maps. It also supplies iterator support, direct-value access, mmap support, hashing, and callback iteration.

## Important APIs/Data Structures
- `struct bpf_array` and `struct bpf_array_aux` are used through included BPF headers; this file fills values, percpu pointers, pointer arrays, and tail-call poke tracking.
- Generic array APIs: `array_map_alloc_check()`, `array_map_alloc()`, `array_map_lookup_elem()`, `array_map_update_elem()`, `bpf_array_get_next_key()`, `array_map_free()`, `array_map_mmap()`, and `array_map_get_hash()`.
- Per-cpu APIs: `bpf_array_alloc_percpu()`, `percpu_array_map_lookup_elem()`, `percpu_array_map_lookup_percpu_elem()`, `bpf_percpu_array_copy()`, and `bpf_percpu_array_update()`.
- Iterator/callback support: `bpf_array_map_seq_*()`, `bpf_iter_init_array_map()`, `bpf_iter_fini_array_map()`, and `bpf_for_each_array_elem()`.
- FD-backed arrays: `bpf_fd_array_map_lookup_elem()`, `bpf_fd_array_map_update_elem()`, `__fd_array_map_delete_elem()`, and type-specific get/put callbacks.
- Map ops exported: `array_map_ops`, `percpu_array_map_ops`, `prog_array_map_ops`, `perf_event_array_map_ops`, optional `cgroup_array_map_ops`, and `array_of_maps_map_ops`.

## Control Flow
Map allocation validates key/value sizes and flags, rounds value sizes, optionally expands allocation to power-of-two capacity for Spectre v1 masking, and allocates either flat values, mmapable vmalloc memory, percpu slots, or pointer arrays. Lookup checks index bounds and applies `index_mask`. Updates reject impossible insert semantics for preallocated arrays, handle `BPF_F_LOCK`, and copy/free BTF-described fields.

FD arrays store kernel object pointers by converting user fds through map-specific callbacks. Program arrays additionally track JIT poke descriptors so tail-call targets can be patched when entries change. Perf and cgroup arrays use perf/cgroup reference helpers. Array-of-maps stores inner map pointers based on metadata allocated from `inner_map_fd`.

## Dependencies
- BPF map core, BTF records, map-in-map helpers, verifier/JIT instruction generation, generic batch operations, and BPF iterator infrastructure.
- Per-CPU allocator, RCU, workqueues, mutexes, perf events, cgroups under `CONFIG_CGROUPS`, SHA-256 hashing, and mmap/vmalloc APIs.
- Architecture hook `bpf_arch_poke_desc_update()` for tail-call JIT patching.

## Integration Points
- Included by the BPF syscall build and used by map type registry for many core map types.
- `iter_seq_info` integrates array maps with BPF iterators.
- Program arrays integrate with verifier/JIT tail calls through poke track/untrack/run hooks.
- Perf event arrays integrate with perf fds; cgroup arrays integrate with cgroup fds; array-of-maps integrates with inner map metadata.

## Risks
- Tail-call poke tracking is concurrency-sensitive and depends on `poke_mutex` and stable aux data.
- Per-cpu copy/update paths must avoid leaking rounded padding and must respect CPU-specific flags.
- FD arrays must correctly balance references across update, delete, release, and deferred clear paths.
- The inspected snapshot contains apparent duplicated lines, including a duplicated `array_map_gen_lookup()` signature, duplicated `++*pos`, and duplicated `mutex_lock()` in poke tracking; these are build or behavior risks unless intentionally present in the subset.

## Test/Build Signals
- Build under `CONFIG_BPF_SYSCALL=y`, plus optional `CONFIG_CGROUPS`, `CONFIG_PERF_EVENTS`, and BPF JIT.
- Tests should cover lookup/update/delete semantics for array/percpu arrays, mmap bounds, direct-value address/meta, BTF key validation, iterator reads, `bpf_for_each_map_elem`, tail-call program array updates, perf event array release behavior, and array-of-maps inner pointer lookup.
