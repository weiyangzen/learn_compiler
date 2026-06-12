# Research: sources/linux/kernel/bpf/hashtab.c

## Purpose

This file implements BPF hash-family maps: regular hash, LRU hash, per-CPU hash, LRU per-CPU hash, and hash-of-maps. It covers allocation, lookup, update, delete, batch operations, iterators, BTF field cleanup, memory accounting, generated lookup snippets, and map-in-map fd handling.

## Important APIs/data structures

- `struct bucket` stores an RCU nulls hlist head and an `rqspinlock_t` raw lock for each hash bucket.
- `struct bpf_htab` embeds `struct bpf_map`, memory allocators, bucket array, preallocated element region, freelist or LRU state, extra per-CPU replacement elements, count tracking, hash seed, bucket count, and element size.
- `struct htab_elem` stores hash linkage or freelist linkage, either a per-CPU value pointer or LRU node, the hash, and aligned key/value storage.
- Map ops exported here include `htab_map_ops`, `htab_lru_map_ops`, `htab_percpu_map_ops`, `htab_lru_percpu_map_ops`, and `htab_of_maps_map_ops`.
- Important external syscall helpers include `bpf_percpu_hash_copy()`, `bpf_percpu_hash_update()`, `bpf_fd_htab_map_lookup_elem()`, and `bpf_fd_htab_map_update_elem()`.

## Control flow

Allocation validates flags, key/value sizes, LRU/preallocation constraints, NUMA constraints, zero-seed permissions, and per-CPU value limits. It initializes map metadata, rounds bucket count to a power of two, computes element size, allocates buckets, seeds hashing, chooses count tracking with either `percpu_counter` or `atomic_t`, and sets up either preallocated storage/freelist/LRU or `bpf_mem_alloc` caches. Per-CPU maps allocate per-CPU value storage. Non-preallocated maps install BTF field destructors after BTF checking.

Lookup hashes the key with `jhash`/`jhash2`, selects a bucket, and walks an RCU nulls list. Program lookups return a direct value pointer; LRU lookups mark the LRU node referenced; per-CPU lookups return the current CPU value pointer. Generated lookup methods emit direct-call snippets to `__htab_map_lookup_elem()` and adjust the returned pointer, with special paths for LRU and per-CPU maps.

Regular update validates flags, optionally handles `BPF_F_LOCK` in-place update, locks the bucket, checks existing element state, allocates a replacement element, inserts it at the head, removes the old element, and frees or reuses the old storage. Non-preallocated maps enforce `max_entries` through count tracking. LRU update allocates from LRU before taking the bucket lock to preserve lock ordering. Per-CPU and hash-of-maps updates use in-place update semantics so existing per-CPU storage or inner-map pointers can be replaced safely.

Delete locks the bucket, removes the matching hlist node, unlocks, then returns the element to the freelist/LRU or frees allocator-backed storage. Lookup-and-delete copies the value out, zeroes special fields in the temporary buffer, removes the element, then frees it. Batch lookup/delete walks buckets, dynamically sizes temporary key/value buffers, optionally locks buckets, copies data to user memory outside RCU sections, and defers freeing removed nodes until after bucket unlock to avoid lock-order inversions.

Iterator support stores map/htab state, bucket position, skip count, and optional per-CPU value buffer. It holds RCU while returning elements, runs attached BPF iterator programs with key/value context, and emits an end callback from stop when iteration is complete. `bpf_for_each_hash_elem()` runs a callback over all elements while migration is disabled, using current-CPU values for per-CPU maps.

Freeing destroys active elements, BTF-managed fields, preallocated storage, per-CPU extras, buckets, memory allocators, count tracking, and hash-of-maps inner metadata. Hash-of-maps lookup returns the inner map pointer, while syscall lookup returns an inner map ID through `map_fd_sys_lookup_elem`.

## Dependencies

The implementation depends on BPF map infrastructure, BTF record management, `bpf_mem_alloc`, per-CPU freelists, BPF LRU lists, map-in-map helpers, RCU nulls lists, raw/resilient spin locks, per-CPU counters, jhash, user copy helpers, seq_file/BPF iterator infrastructure, and BPF JIT instruction generation macros.

## Integration points

Verifier and JIT fixups can inline lookups through `map_gen_lookup`. Syscalls use map ops for update/delete/lookup, batch APIs, BTF pretty printing, and map-in-map fd conversion. BPF helpers use `map_for_each_callback`, per-CPU lookup/update helpers, and iterator seq info. BTF integration supplies special field cleanup for values containing kernel-managed objects or locks.

## Risks

The locking model is delicate: bucket locks may run from arbitrary BPF contexts and LRU lock ordering must remain LRU-before-bucket, so freeing is often deferred until after unlock. RCU nulls lookup requires retrying when elements move buckets. Preallocated maps reuse storage through freelists and per-CPU extra elements, making BTF field cleanup before reuse important. Per-CPU update flags encode CPU selection in high bits and must be validated. Batch operations combine user copies, RCU, bucket locks, and deferred frees. Hash-of-maps must balance inner map references on replacement, deletion, batch delete, and map free.

## Test/build signals

Build coverage should include all hash map variants, BTF-enabled values, preallocated and `BPF_F_NO_PREALLOC` maps, LRU common and per-CPU LRU, map-in-map support, iterator support, and JIT generated lookup support. Runtime tests should cover allocation validation, hash collisions, lookup/update/delete flags, `BPF_F_LOCK`, LRU eviction, per-CPU copy/update with `BPF_F_CPU` and `BPF_F_ALL_CPUS`, lookup-and-delete, batch lookup/delete/update/delete, iterator output and end callbacks, `for_each_map_elem`, memory accounting, BTF field destructor paths, and inner-map refcount balancing.
