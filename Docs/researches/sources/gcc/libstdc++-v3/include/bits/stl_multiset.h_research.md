# Research: sources/gcc/libstdc++-v3/include/bits/stl_multiset.h

## Purpose
`bits/stl_multiset.h` implements `std::multiset`, the ordered associative container of keys-only values with equivalent-key semantics. It is the set analogue of `multimap`: the backing tree stores keys as values, iterators are effectively const to protect ordering, and duplicate keys are allowed.

## Important APIs/Data Structures
- `std::multiset<_Key, _Compare, _Alloc>`: the public container, where `key_type` and `value_type` are both `_Key`.
- `_Rep_type`: `_Rb_tree<key_type, value_type, _Identity<value_type>, key_compare, _Key_alloc_type>`, meaning tree ordering is driven directly by the stored key/value.
- `_M_t`: the red-black tree member that owns all nodes and all balancing/search behavior.
- Iterator aliases intentionally resolve to `_Rep_type::const_iterator` even for `iterator`, reflecting the standard rule that set keys are not mutable through iterators.
- Optional `node_type` appears under node-extract support, letting elements move structurally between compatible `set`/`multiset` instances.

## Control Flow
- Constructors select comparator and allocator, then populate the tree with `_M_insert_range_equal` for ranges or initializer lists.
- `emplace`, `insert`, hinted insertions, and `insert_range` all funnel into `_M_t`'s equal-key insertion members. No uniqueness filter is applied.
- Node extraction and reinsertion reuse the tree's extract/reinsert helpers, with `merge` bridging both `multiset` and `set` through `_Rb_tree_merge_helper`.
- Erasure by iterator or range delegates directly to `_M_t.erase`, while erasure by key removes all matching keys via `_M_t.erase(__x)` or transparent `_M_erase_tr`.
- Lookup operations (`find`, `count`, `contains`, `lower_bound`, `upper_bound`, `equal_range`) are thin wrappers over tree calls, with transparent overloads enabled when the comparator supports them.
- The file ends with an `_Rb_tree_merge_helper` specialization that grants compatible `set` and `multiset` instances access to each other's `_M_t`, enabling merge without exposing tree internals publicly.

## Dependencies
- Includes `bits/concept_check.h`, `initializer_list` in C++11+, and `bits/ranges_base.h` in C++23 builds.
- Depends on `_Rb_tree`, `_Identity`, allocator traits, type traits, and namespace/configuration macros supplied by surrounding libstdc++ headers.
- Assumes inclusion from `<set>`, which provides the actual tree implementation and sibling container declarations.

## Integration Points
- `<set>` is the public wrapper that pulls this implementation header in.
- `set` is forward-declared and directly integrated through merge support and the private `_Rb_tree_merge_helper` specialization at the end of the file.
- Transparent lookup/erasure integrates this container with user comparators exposing `is_transparent`, forwarding to `_M_t`'s `_tr` helper family.
- Iterator constness is a deliberate integration choice with the standard associative container model, preventing users from mutating keys in place and violating tree ordering.

## Risks
- Accidentally exposing mutable iteration or using unique-key tree operations would violate core `multiset` semantics.
- Because `erase(key)` removes all equivalent keys, behavioral regressions can be larger than in single-key containers and may only appear with duplicate-heavy workloads.
- Merge between `set` and `multiset` relies on friendship-based access to `_M_t`; this is efficient but tightly couples the container wrappers to tree internals and ABI layout.
- As with the other tree wrappers, comparator inconsistency can silently corrupt ordering assumptions without local defensive checks.

## Test/Build Signals
- Compile-time `static_assert`s validate that `_Key` is non-cv-qualified and allocator `value_type` matches `_Key`, which is an important template-usage signal.
- Useful behavioral tests include duplicate insertion order/count, `equal_range` width, iterator immutability, merge from `set` into `multiset`, and transparent lookup with custom comparators.
- Separate builds across older and newer standards matter because node-handle, heterogeneous operations, and range insertion are all feature-gated.
- The helper specialization at the bottom is a strong clue that integration tests around `merge` are necessary; that code path depends on privileged cross-container access rather than only public APIs.
