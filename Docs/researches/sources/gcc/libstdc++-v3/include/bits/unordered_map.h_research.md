# Research: sources/gcc/libstdc++-v3/include/bits/unordered_map.h

## Purpose
`unordered_map.h` implements the public `std::unordered_map` and `std::unordered_multimap` container adapters on top of libstdc++’s internal `_Hashtable`. It exposes the standard constructors, modifiers, lookup APIs, bucket/hash-policy controls, deduction guides, non-member comparisons, swaps, and node-merge support.

## Important APIs/data structures
- Alias templates `__umap_traits` / `__ummap_traits` and `__umap_hashtable` / `__ummap_hashtable` configure `_Hashtable` for unique-key and equivalent-key map semantics.
- `unordered_map<_Key, _Tp, _Hash, _Pred, _Alloc>` stores a single `_Hashtable _M_h` and forwards almost all behavior to it.
- Public type aliases are taken from `_Hashtable`, including key/mapped/value types, iterators, local iterators, allocator type, and optional `node_type` / `insert_return_type`.
- Constructor families support default, bucket-count, iterator-range, allocator-extended, initializer-list, and C++23 `from_range_t` forms.
- Core modifiers include `emplace`, `emplace_hint`, `insert`, `insert_range`, `try_emplace`, `insert_or_assign`, `erase`, `clear`, `swap`, `extract`, `merge`, `rehash`, and `reserve`.
- Lookup and access APIs include `find`, `count`, `contains`, `equal_range`, `operator[]`, and `at`, with heterogeneous overloads enabled by feature macros.
- The file also defines deduction guides, non-member `swap`, `operator==`/`operator!=`, and `_Hash_merge_helper` specializations that grant compatible map types access to `_M_h` during merge operations.
- `unordered_multimap` is implemented in the same header with a parallel adapter structure for equivalent-key semantics.

## Control flow
- `unordered_map` is mostly a thin forwarding layer. Constructors initialize `_M_h` directly or default-construct it and then call insertion helpers such as `insert_range`.
- Insert-like APIs route to `_Hashtable` entry points:
  - `emplace` / `insert` delegate to `_M_h.emplace` or `_M_h.insert`
  - `try_emplace` routes through `_M_h.try_emplace`
  - `insert_or_assign` first attempts emplacement, then overwrites `mapped_type` when insertion fails
- Node-handle APIs call `_M_h.extract` and `_M_h._M_reinsert_node`.
- Merge APIs use `_Hash_merge_helper::_S_get_table` to access another container’s backing table, then call `_M_h._M_merge_unique` for `unordered_map`.
- Lookup methods (`find`, `count`, `equal_range`, `contains`) forward to either ordinary `_Hashtable` methods or transparent lookup helpers like `_M_find_tr` when heterogeneous lookup is enabled.
- `operator[]` delegates to `_Hashtable` subscript support, creating a default-initialized mapped value on misses; `at` delegates to `_M_h.at`, which throws on missing keys.
- Bucket inspection and hash policy methods (`bucket_count`, `bucket`, `load_factor`, `rehash`, `reserve`) are direct projections of `_Hashtable` state/control.
- Non-member equality compares backing tables through `_M_h._M_equal`.

## Dependencies
- Internal headers: `bits/hashtable.h`, `bits/allocator.h`, `bits/functional_hash.h`, `bits/stl_function.h`, and optionally `bits/ranges_base.h` for range construction/insertion.
- The implementation is heavily feature-macro gated:
  - `__glibcxx_containers_ranges` for C++23 range constructors/insertion
  - `__glibcxx_node_extract` for node handles and merge
  - `__glibcxx_unordered_map_try_emplace` for try-emplace / insert-or-assign
  - `__glibcxx_generic_unordered_lookup` and heterogeneous insertion/erasure macros for transparent APIs
- All real hashing, bucket management, allocator behavior, and iterator mechanics live in `_Hashtable` and associated policy types, not in this file.

## Integration points
- This header is the internal implementation file behind public `<unordered_map>`.
- It binds public container semantics to `_Hashtable` via `__detail::_Select1st`, `_Mod_range_hashing`, `_Default_ranged_hash`, and `_Prime_rehash_policy`.
- Transparent lookup/insertion overloads integrate with hash/equality functors that support heterogeneous keys.
- Node extraction and merge support interoperate across `unordered_map` and `unordered_multimap` instances with compatible key/value/allocator layouts.
- Deduction guides and `from_range_t` constructors connect the container to CTAD and C++23 ranges-based construction patterns.

## Risks
- Because the class is mostly a forwarding wrapper, subtle semantic bugs can arise from choosing the wrong `_Hashtable` entry point even if the wrapper code looks trivial.
- Feature-macro branching creates many API surfaces that only exist in particular language/library modes, so behavior can differ substantially across builds.
- `operator[]` implicitly inserts default-constructed mapped values on misses; wrappers around it must preserve this side effect exactly.
- Merge and node-handle support rely on friend access and compatible table internals. Changes to `_Hashtable` contracts can silently break these operations.
- Load-factor, bucket-count, and iterator behavior are delegated, so the observable performance characteristics of this header are tightly coupled to rehash-policy internals outside the file.

## Test/build signals
- The header contains libstdc++ defect-resolution comments for allocator-extended constructors and insertion behavior, which mark known conformance-sensitive paths.
- Extensive CTAD deduction guides and feature-gated overload sets create many compile-time signature checks even without runtime execution.
- Equality and swap are implemented as inline non-members, giving direct ABI-visible hooks that are easy to cover in tests.
- There are no standalone tests in the file; meaningful verification depends on the broader unordered-container testsuite and on `_Hashtable` correctness.
