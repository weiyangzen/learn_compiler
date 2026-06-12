# Research: sources/gcc/libgfortran/caf/shmem/hashmap.c

## Purpose
`hashmap.c` implements the shared-memory hashmap that maps logical coarray allocation ids (`memid`) to shared-memory blocks plus reference counts. It is the naming layer that lets all images agree on which shared block backs a given coarray or team metadata object.

## Important APIs/data structures
- Internal `hashmap_entry` with `id`, pointer `p`, size `s`, `max_lookahead`, and `refcnt`.
- Public functions `hashmap_init`, `hashmap_init_supervisor`, `hashmap_get`, `hashmap_set`, `hashmap_inc`, `hashmap_dec`.
- Helpers to interpret results: `hm_search_result_size`, `hm_search_result_ptr`, `hm_search_result_contains`.
- Resize helpers `enlarge_hashmap_mem` and `resize_hm`.

## Control flow
Initialization allocates an initial table in shared memory and zeros it. Lookup hashes the `memid`, scans within a bounded lookahead window, and returns either a hit or a null result. Insertion finds an empty slot near the expected position; if the local neighborhood is full, the table is resized and all live entries are rehashed into the new table. Reference-count changes happen in place and remove entries when the count reaches zero.

## Dependencies
- `hashmap.h`
- `allocator.c` for storage management
- Shared-memory pointer conversion macros

## Integration points
`alloc.c` is the main consumer. Through that path, this hashmap participates in nearly every SHMEM coarray registration and free.

## Risks
- The probing strategy uses a fixed `CRITICAL_LOOKAHEAD`; pathological clustering can trigger repeated resizes.
- Entry deletion clears slots without broader tombstone handling, so correctness relies on the `max_lookahead` scheme.
- Global `n_ent` is file-static and not obviously synchronized across processes.

## Test/build signals
- Repeated insert/remove/reinsert workloads are important.
- Cross-image allocation reuse by identical `memid` values is the key functional signal.
