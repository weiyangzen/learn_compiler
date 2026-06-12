# Research: sources/gcc/libstdc++-v3/include/bits/stl_map.h

## Purpose
`bits/stl_map.h` implements `std::map`, the ordered associative container with unique keys. The header wraps libstdc++'s `_Rb_tree` into the `map` interface, adding map-specific element access (`operator[]`, `at`), unique-key insertion semantics, allocator wiring, node extraction/merge, and newer standard features such as heterogeneous lookup, range insertion, and `insert_or_assign`.

## Important APIs/Data Structures
- `std::map<_Key, _Tp, _Compare, _Alloc>`: the primary container, storing `value_type = std::pair<const _Key, _Tp>`.
- `value_compare`: comparator adaptor that compares full `value_type` objects by key via the stored `key_compare`.
- `_Rep_type`: alias for `_Rb_tree<key_type, value_type, _Select1st<value_type>, key_compare, _Pair_alloc_type>`, which is the actual storage and balancing engine.
- `_M_t`: the sole data member, an `_Rb_tree` instance. Nearly all lookup, insertion, erasure, merge, and traversal semantics delegate to this object.
- Feature-specific types such as `node_type` and `insert_return_type` appear when node extraction is enabled, allowing detached tree nodes to move between compatible containers.

## Control Flow
- Most operations are thin semantic layers over `_M_t`. Construction chooses comparator and allocator, then either defaults to an empty tree or forwards ranges/initializer lists to `_M_t._M_insert_range_unique`.
- `operator[]` and `at` perform `lower_bound` first. If the lower-bound iterator does not match the key, `operator[]` inserts a default-constructed mapped value at that position, while `at` throws `std::out_of_range` via `__throw_out_of_range`.
- Unique insertion paths are optimized around pre-lookup. `emplace`, `insert`, `try_emplace`, and `insert_or_assign` often call `lower_bound` or tree-specific hint-position helpers, check comparator equivalence, and only construct/insert when no equivalent key exists.
- Hint-based modifiers use `_M_t._M_get_insert_hint_unique_pos` or `_M_t._M_emplace_hint_unique` to avoid full lookup when the caller provides a correct position.
- Erasure, lookup, bounds queries, and range queries are straightforward delegates to `_M_t.erase`, `_M_t.find`, `_M_t.lower_bound`, `_M_t.upper_bound`, and `_M_t.equal_range`.
- C++17+ node-handle support extracts a tree node from `_M_t`, passes it around detached, and reinserts it with `_M_reinsert_node_unique` or `_M_reinsert_node_hint_unique`.
- Merge is implemented by exposing the peer container's underlying tree through `_Rb_tree_merge_helper` and then calling `_M_t._M_merge_unique`, preserving the unique-key invariant while moving only admissible nodes.

## Dependencies
- Includes `bits/stdexcept_throw.h` for `map::at` failures and `bits/concept_check.h` for concept requirements.
- Uses `initializer_list` and `tuple` in C++11+ modes for piecewise construction and braced initialization.
- C++23 range insertion depends on `bits/ranges_base.h`.
- The implementation assumes `_Rb_tree`, `_Select1st`, allocator traits, type traits, and libstdc++ feature macros are provided by surrounding `<map>` and other internal headers.

## Integration Points
- `<map>` provides the surrounding context and the `_Rb_tree` definition this header expects.
- `multimap` is forward-declared and directly integrated through `merge` overloads that can absorb nodes from a compatible `multimap`.
- Heterogeneous lookup/insertion/erasure hooks integrate with transparent comparators by forwarding to `_M_t._M_find_tr`, `_M_count_tr`, `_M_get_insert_unique_pos_tr`, and similar tree internals.
- Node-handle APIs let this container exchange ownership with other ordered associative containers that share allocator and key/value compatibility.

## Risks
- Correctness depends on the `_Rb_tree` contract. This header adds semantic policy on top of tree primitives; mistakes in the pre-check logic for unique insertion can produce duplicate keys or missed assignments.
- `operator[]` and `try_emplace` rely on default construction and piecewise construction. Changes here can regress exception behavior or unnecessarily construct mapped values.
- Feature-macro branching is dense: C++17 node handles, C++23 ranges, C++26 heterogeneous insertion, and hosted-only sections all create distinct code paths that must remain behaviorally consistent.
- Comparator equivalence drives lookup and insertion decisions. Non-strict or inconsistent comparators can break assumptions silently.
- Merge/extract APIs expose ownership transfer across containers, which increases allocator-compatibility and invalidation surface area.

## Test/Build Signals
- Compile-time checks include allocator/value-type `static_assert`s and concept requirements, signaling that this header is expected to fail early for invalid allocator bindings.
- Rich API coverage across standards is a build signal: `operator[]`, `at`, unique insertions, hint insertions, range insertion, extraction, and merge all vary with language mode.
- Good behavioral tests would cover duplicate-key rejection, `insert_or_assign` overwrite semantics, exception from `at`, heterogeneous lookup with transparent comparators, and merge between `map` and `multimap`.
- Because the container is just a policy wrapper over `_Rb_tree`, regressions often surface as tree-balancing or ordering bugs only under mixed operations, so integration-style tests are more valuable than isolated unit stubs.
