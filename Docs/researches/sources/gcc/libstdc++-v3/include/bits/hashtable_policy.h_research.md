# Research: sources/gcc/libstdc++-v3/include/bits/hashtable_policy.h

## Purpose
This internal libstdc++ header provides the policy-layer machinery underneath `std::unordered_map`, `std::unordered_set`, and their multi-key variants. It does not define the public containers directly; instead it supplies node layouts, iterator types, allocation helpers, hash/equality wrappers, and rehash policies that `_Hashtable` composes into the final container implementation.

## Important APIs/data structures
- `_Hashtable_traits<_Cache_hash_code, _Constant_iterators, _Unique_keys>` encodes whether nodes cache hashes, whether iterators are mutable, and whether duplicate keys are allowed.
- `_Hash_node_base`, `_Hash_node_value_base<_Value>`, `_Hash_node_code_cache<true>`, and `_Hash_node<_Value, _Cache_hash_code>` define the singly-linked node layout used by all unordered containers.
- `_Node_iterator` and `_Node_const_iterator` provide forward iteration over the global node chain.
- `_Local_iterator_base`, `_Local_iterator`, and `_Local_const_iterator` implement per-bucket traversal, with separate specializations depending on whether hash codes are cached.
- `_Hash_code_base` wraps the hash functor and centralizes hash-code computation plus bucket-index mapping through `_RangeHash`.
- `_Hashtable_base` layers equality comparison on top of `_Hash_code_base`, including transparent lookup helpers and cached-hash short-circuiting.
- `_Hashtable_alloc` owns allocator rebinding for node objects and bucket arrays, and exposes `_M_allocate_node`, `_M_deallocate_node`, `_M_allocate_buckets`, and related teardown helpers.
- `_ReuseOrAllocNode` and `_AllocNode` are node-generator functors used during insert/rehash style operations.
- `_Prime_rehash_policy` and `_Power2_rehash_policy` decide future bucket counts and load-factor thresholds; `_Mod_range_hashing` and `_Mask_range_hashing` map hash codes into bucket indices.

## Control flow
- Construction/insertion paths use `_AllocNode` or `_ReuseOrAllocNode` to produce nodes. `_ReuseOrAllocNode` first tries to recycle nodes from a linked pool, either assigning into the stored value or destroying/reconstructing it when direct assignment is not valid.
- Node allocation goes through `_Hashtable_alloc::_M_allocate_node`, which allocates raw node storage, placement-news the node shell, constructs the element payload, and unwinds by destroying/deallocating on exceptions.
- Iteration is split into global-chain iteration and local bucket iteration. Global iterators simply follow `_M_next()`. Local iterators increment globally first and then null themselves out once the computed bucket no longer matches the bucket they were created for.
- Lookup/equality checks flow through `_Hashtable_base::_M_equals` / `_M_equals_tr`. When hash caching is enabled they compare stored hash codes before invoking key equality, avoiding expensive equality checks on mismatched buckets.
- Rehash decisions flow through `_Prime_rehash_policy::_M_need_rehash` or `_Power2_rehash_policy::_M_need_rehash`, which compare projected element count against `_M_next_resize`. `_Power2_rehash_policy` grows with `__clp2` and sets a future threshold based on `max_load_factor`.
- `_RehashStateGuard` snapshots a policy state and restores it on scope exit unless released, protecting rehash bookkeeping from partial updates.

## Dependencies
- Standard headers and internals: `<tuple>`, `<bits/stdexcept_throw.h>`, `<bits/functional_hash.h>`, `<bits/stl_algobase.h>`, `<bits/stl_pair.h>`.
- GNU extensions: `<ext/aligned_buffer.h>`, `<ext/alloc_traits.h>`, `<ext/numeric_traits.h>`.
- The file assumes `_Hashtable` exists as the integrating owner type and deliberately exposes friend/internal hooks to it.

## Integration points
- `_Hashtable` is forward-declared here and is the main consumer of nearly every type in this file.
- Public unordered containers inherit behavior indirectly through `_Hashtable`, so changes here affect insertion, lookup, iteration, allocator behavior, and load-factor growth across the whole unordered-container family.
- Hash functors and equality predicates supplied by container instantiations are stored via `_Hashtable_ebo_helper`, allowing empty-base optimization.
- Local iterator behavior depends on `_RangeHash` and on whether nodes cache hash codes, so policy selection affects both runtime cost and iterator state layout.

## Risks
- Hash/equality assumptions are enforced with `static_assert`; incompatible custom functors fail at compile time deep in internals and can be difficult to diagnose from user code.
- Cached-hash and non-cached specializations must remain behaviorally aligned; divergence would create subtle lookup or local-iteration bugs.
- `_Power2_rehash_policy` can intentionally stop respecting `max_load_factor` after reaching the largest bucket size representable by its growth model.
- Allocation code manually sequences raw allocation, placement construction, and deallocation. Small mistakes here would surface as leaks, double-destroys, or iterator corruption.
- Local iterators in the non-cached case keep an internally constructed hash object in union storage and manage lifetime manually, which raises maintenance risk around copying/destruction paths.

## Test/build signals
- This header is internal and header-only for the pieces shown, so its main build signal is successful template instantiation through unordered-container builds.
- Feature correctness is strongly tied to libstdc++ unordered-container tests: allocator propagation, transparent lookup, local iterator behavior, rehash/load-factor growth, and exception-safety scenarios all exercise code defined here.
- Presence of defect-resolution comments such as LWG 253, 3420, and others indicates this file is used to encode standards conformance fixes and is likely covered by corresponding regression tests elsewhere in the libstdc++ testsuite.
