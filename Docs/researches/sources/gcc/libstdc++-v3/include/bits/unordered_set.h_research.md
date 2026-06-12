# Research: sources/gcc/libstdc++-v3/include/bits/unordered_set.h

## Purpose
This header is the libstdc++ internal implementation layer behind the public `std::unordered_set` and `std::unordered_multiset` interfaces. It does not implement hashing itself; instead it wraps a configured `_Hashtable` instance and exposes the standard container API, plus feature-gated extensions for node extraction, heterogeneous lookup/erasure/insertion, range construction, and deduction guides.

## Important APIs/Data Structures
`__uset_traits` and `__umset_traits` configure `_Hashtable_traits` for unique-key and equivalent-key containers. `__uset_hashtable` and `__umset_hashtable` are the core aliases that bind `_Hashtable` to identity key extraction, hash/equality predicates, modulo range hashing, default ranged hashing, and `_Prime_rehash_policy`.

`unordered_set` stores one member, `_Hashtable _M_h`, and nearly every public method forwards into that object. Key API groups are constructors, `emplace`/`insert`, `extract`/node reinsertion, `merge`, lookup (`find`, `count`, `contains`, `equal_range`), bucket inspection, and hash-policy controls (`load_factor`, `max_load_factor`, `rehash`, `reserve`).

`unordered_multiset` mirrors the same structure but uses the multiset hashtable alias and the multi-node reinsertion/merge paths. `_Hash_merge_helper` is the integration shim that grants compatible set/multiset specializations access to each others’ `_M_h` tables during `merge`.

## Control Flow
Container operations are deliberately thin wrappers. Construction chooses an `_M_h` constructor or builds an empty table and then calls `insert_range` for C++23 range construction. Most modifiers delegate directly:

- `emplace` and ordinary `insert` forward to `_M_h.emplace` or `_M_h.insert`.
- Node-handle reinsertion goes through `_M_h._M_reinsert_node` for `unordered_set` and `_M_h._M_reinsert_node_multi` for `unordered_multiset`.
- `merge` resolves the source table through `_Hash_merge_helper` and then calls `_M_merge_unique` or `_M_merge_multi`.
- Generic lookup and heterogeneous operations are enabled only under feature macros and dispatch to `_M_find_tr`, `_M_count_tr`, `_M_equal_range_tr`, `_M_extract_tr`, `_M_erase_tr`, `_M_insert_tr`, or `_M_bucket_tr`.

Range insertion differs between the two containers. `unordered_set::insert_range` just iterates and emplaces. `unordered_multiset::insert_range` first sizes the table with `_M_h._M_rehash_insert(...)` when the range is forward/sized, then emplaces. That is a notable asymmetry in pre-sizing behavior.

## Dependencies
Direct dependencies are `bits/hashtable.h`, `bits/allocator.h`, `bits/functional_hash.h`, and `bits/stl_function.h`. C++23 range paths additionally depend on `bits/ranges_base.h`. The file also relies on many feature-test/configuration macros such as `__glibcxx_containers_ranges`, `__glibcxx_node_extract`, `__glibcxx_generic_unordered_lookup`, and the heterogeneous insertion/erasure gates.

## Integration Points
The header is the public API adapter for libstdc++’s hashtable engine. Any change here must stay consistent with `_Hashtable` constructor signatures, node-handle protocols, merge helpers, and transparent lookup hooks.

It also integrates with:

- CTAD through a large set of deduction guides.
- C++23 `from_range_t` and `insert_range`.
- C++17 node extraction/merge.
- C++20/C++23/C++26 heterogeneous lookup, erasure, and insertion support.
- Equality operators and non-member `swap`.

## Risks
The main risk is feature-macro skew: this header assumes the underlying `_Hashtable` exposes the corresponding `_M_*` hooks whenever a language/hosted feature macro is enabled. If those drift apart, failures appear as template substitution errors deep in container code.

The wrapper style also means semantic bugs can hide in small differences between seemingly identical paths. The `insert_range` asymmetry between set and multiset is one example worth noticing when analyzing performance behavior. Merge and node-handle logic also depend on allocator/hash/equality compatibility rules that are enforced indirectly through `_Hashtable`.

## Test/Build Signals
Build signals are mostly compile-time:

- C++17 enables node extraction and merge helpers.
- C++20 enables generic transparent lookup.
- C++23 enables `from_range` and `insert_range`.
- C++23/C++26 gates heterogeneous erasure/insertion paths.

Good validation signals are libstdc++ container conformance tests covering CTAD, node handles, merge across set/multiset, transparent hashing/equality, bucket policy behavior, and range construction in multiple language modes.
