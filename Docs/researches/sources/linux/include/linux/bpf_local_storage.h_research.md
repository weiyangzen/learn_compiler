# Research: sources/linux/include/linux/bpf_local_storage.h

## Purpose
This header defines the generic BPF local storage framework used to attach map-defined storage values to kernel objects such as sockets, inodes, tasks, or cgroups. The object owns the storage elements, while the map tracks all elements for destruction and update operations.

## Important APIs and Data Structures
- `struct bpf_local_storage_map_bucket` combines an hlist and rqspinlock for bucketed map-side element tracking.
- `struct bpf_local_storage_map` embeds `struct bpf_map`, bucket metadata, element size, and cache index.
- `struct bpf_local_storage_data` stores the owning storage map pointer and aligned value bytes.
- Element state bits include `SELEM_MAP_UNLINKED`, `SELEM_STORAGE_UNLINKED`, `SELEM_UNLINKED`, and `SELEM_TOFREE`.
- `struct bpf_local_storage_elem` links one storage value into both the map and object storage lists and owns the actual `sdata`.
- `struct bpf_local_storage` is the per-object mini-map: small lookup cache, element list, owner pointer, RCU head, rqspinlock, memory charge, and owner refcount.
- `struct bpf_local_storage_cache` and `DEFINE_BPF_STORAGE_CACHE()` manage cache-index allocation/usage.
- Key APIs cover map allocation/checking/freeing, lookup, cache insertion, destruction, BTF checks, element link/unlink/alloc/free, object storage allocation, update, and memory usage.

## Control Flow
Map creation validates attributes and allocates bucketed tracking state. On update, the framework allocates an element, links it to the object-owned `bpf_local_storage` list and the map bucket list, and optionally updates the lookup cache. Lookups first check the small RCU-protected cache by map pointer, then scan the object's element list. Destroy paths unlink elements from both ownership dimensions and defer freeing through RCU or delayed free nodes where required.

## Dependencies
The header depends on BPF core, filters, RCU hlist traversal, kernel lists, hashing, BPF memory allocator, BTF UAPI definitions, and rqspinlocks. It uses `bpf_rcu_lock_held()` from BPF core to validate lockless cache dereference.

## Integration Points
It underpins map types such as socket, inode, task, and other local-storage maps. Map implementations provide owner storage pointers and charge/uncharge callbacks through `bpf_map_ops`. LSM and networking code use these APIs to free object-local storage during object teardown.

## Risks
There are two ownership axes, so unlink state must be maintained carefully to avoid leaks, double frees, or stale cache entries. The fast-path cache is RCU-protected and depends on correct lock/RCU context. Value-size limits subtract stack and element overhead from allocator maxima. Memory charging and owner refcounting must stay paired when map destruction races with owner teardown.

## Test/Build Signals
Signals include BPF local-storage selftests for create/update/delete/lookup, object teardown with live maps, map destruction with live objects, BTF validation, concurrent lookups and updates under RCU, memcg accounting, and lockdep coverage of rqspinlock paths.
