# Research: sources/gcc/libstdc++-v3/include/bits/hashtable.h

## Purpose
`hashtable.h` implements libstdc++’s core `_Hashtable` engine used by `unordered_map`, `unordered_set`, and related containers. It is the central node/bucket container that combines hashing, key extraction, equality, rehash policy, allocator management, and iterator support into the runtime backbone for unordered associative containers.

## Important APIs/Data Structures
- `template<class ...> class _Hashtable`: the primary container template parameterized by key/value, allocator, hash/equality functors, bucket-mapping policy, rehash policy, and compile-time traits.
- Bucket/node model:
  `_M_buckets`, `_M_before_begin`, `_M_bucket_count`, `_M_element_count`, and node types from `__detail::_Hash_node`.
- Trait-driven aliases: `__hash_cached`, `__constant_iterators`, `__unique_keys`, iterator/local_iterator types, and allocator rebound node types.
- `_Scoped_node`: RAII helper that owns an allocated node until insertion succeeds.
- Internal search/insertion helpers:
  `_M_bucket_index`, `_M_find_before_node`, `_M_insert_unique_node`, `_M_insert_multi_node`, `_M_emplace_uniq`, `_M_emplace_multi`.
- Erase/rehash helpers:
  `_M_erase`, `_M_erase_some`, `_M_rehash_insert`, `_M_rehash`, `_M_insert_bucket_begin`, `_M_remove_bucket_begin`.
- Public container surface includes iteration, bucket inspection, lookup, insertion, erasure, `clear`, `rehash`, `reserve`, node extraction, and merge support.

## Control Flow
- The structure is a singly linked node chain plus a bucket array whose non-empty entries point to the node before the first node in that bucket. This makes insertion/erasure behave like `forward_list::insert_after` and `erase_after`.
- Insert paths compute a hash code, map it to a bucket, optionally search for an equivalent key, and then use `_Scoped_node` plus `_M_insert_unique_node` or `_M_insert_multi_node`. Before linking, `_M_need_rehash` from the rehash policy may trigger `_M_rehash`.
- Lookup uses either linear traversal for very small containers or hash/bucket-directed search with `_M_find_before_node[_tr]`, depending on size and transparency overload.
- Erase first finds the predecessor node, unlinks the target, updates bucket sentinels if the removed node was bucket-begin, destroys the node, and decrements element count.
- Rehash allocates a new bucket array, walks the existing node chain, recomputes bucket placement, rebuilds bucket sentinel links, then swaps in the new bucket array.
- Node-handle extraction and merge paths reuse the same internal unlink/link primitives, moving actual nodes between compatible hashtables instead of re-creating values.

## Dependencies
- Depends heavily on `bits/hashtable_policy.h` for node, iterator, allocator, and policy primitives.
- Uses `bits/enable_special_members.h`, `bits/stl_algobase.h`, `bits/stl_function.h`, and optionally `bits/node_handle.h`.
- Consumes `std::hash` behavior and `__is_fast_hash` from `functional_hash.h`.

## Integration Points
- This header is the implementation substrate behind the public unordered containers; `unordered_map` and `unordered_set` are largely thin wrappers around specific `_Hashtable` instantiations.
- Hash-function performance traits from `functional_hash.h` decide whether nodes cache hash codes, affecting both performance and layout.
- Transparent lookup and merge/extract support connect `_Hashtable` to newer standard-library features like heterogeneous lookup and node handles.

## Risks
- This is one of the highest-risk headers in libstdc++: small changes can affect ABI, iterator validity, exception safety, complexity guarantees, and conformance across all unordered containers.
- Bucket bookkeeping is subtle because bucket entries point to predecessor nodes, not directly to bucket heads; bugs here corrupt iteration or erase behavior quickly.
- Rehash and merge paths must preserve exception safety while manipulating raw nodes and allocators.
- Hash-code caching policy is trait-driven and ABI-visible; inconsistent assumptions across compilation units can cause hard-to-debug failures.

## Test/Build Signals
- Contains extensive `static_assert` diagnostics for allocator, hash, range-hash, and key-extractor requirements, so build failures are an intentional part of the contract.
- Feature-guarded node extraction/merge support appears only when `__glibcxx_node_extract` is enabled, making C++17+ coverage important.
- The comments explicitly explain the data-structure invariants and design rationale, which is a strong signal that regression tests should target bucket-begin maintenance, rehash stability, transparent lookup, and node-handle transfers.
