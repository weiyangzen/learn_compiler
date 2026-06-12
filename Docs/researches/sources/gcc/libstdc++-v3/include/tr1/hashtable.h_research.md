# Research: sources/gcc/libstdc++-v3/include/tr1/hashtable.h

## Purpose
This internal TR1 header provides the concrete `_Hashtable` implementation used by `tr1/unordered_set` and `tr1/unordered_map`. It owns bucket storage, node allocation, iterator entry points, insertion/erase logic, and rehash orchestration.

## Important APIs/data structures
- `template<class ...> class _Hashtable`: the main container template parameterized by key/value types, allocator, key extractor, equality, hash policies, rehash policy, and booleans for cached hash codes, constant iterators, and unique keys.
- Internal state: `_M_node_allocator`, `_M_buckets`, `_M_bucket_count`, `_M_element_count`, `_M_rehash_policy`.
- Iterator types from policy code: `local_iterator`, `const_local_iterator`, `iterator`, `const_iterator`.
- Allocation helpers: `_M_allocate_node`, `_M_deallocate_node`, `_M_allocate_buckets`, `_M_deallocate_buckets`.
- Core operations: `find`, `count`, `equal_range`, `insert`, `erase`, `clear`, `rehash`, `swap`.

## Control flow
- Construction asks the rehash policy for an initial bucket count, then allocates a bucket array with a sentinel slot.
- Range construction estimates forward-iterator distance, chooses a bucket count large enough for the hint or estimated element count, then inserts each element inside a try/catch block that clears partial state on failure.
- Lookup (`find`, `count`, `equal_range`) computes a hash code and bucket index through `_Hash_code_base`, then walks the bucket chain.
- Unique insertion checks for an existing node before calling `_M_insert_bucket`; multi insertion may rehash first, then inserts after the first equivalent node or at the bucket head.
- `erase(const key_type&)` scans the target chain, deletes matching nodes, and preserves correctness when the key argument aliases an element key.
- `rehash` allocates a new bucket array and relinks existing nodes into new buckets; if hashing throws during migration it drops all nodes because the previous arrangement cannot be reconstructed safely.

## Dependencies
- Includes `<tr1/hashtable_policy.h>` for node, iterator, rehash, hash-code, and map-behavior policies.
- Includes `<ext/alloc_traits.h>` for allocator rebinding and swap helpers.
- Relies on `_Rehash_base`, `_Hash_code_base`, and `_Map_base` base classes for policy-driven API surface.

## Integration points
- `tr1/unordered_map.h` and `tr1/unordered_set.h` instantiate `_Hashtable` with different extractors, uniqueness flags, and iterator mutability.
- `_Map_base` can add `mapped_type` and `operator[]` behavior for map-like instantiations.
- `_Rehash_base` exposes `max_load_factor` only when the selected policy is `_Prime_rehash_policy`.

## Risks
- Rehash failure on a throwing hash function destroys all elements instead of restoring the previous layout.
- The bucket iterator logic depends on a non-null sentinel at the end of the bucket array.
- Performance and memory behavior depend heavily on policy choices such as cached hash codes and prime-growth rehashing.

## Test/build signals
- The file is marked as an internal header and not intended for direct inclusion.
- Heavy use of exception cleanup paths, allocator rebinding, and template specialization indicates it is a central correctness-sensitive implementation unit for TR1 unordered containers.
- No standalone tests or build rules appear in this file; validation is expected through unordered container builds and library tests that include it transitively.
