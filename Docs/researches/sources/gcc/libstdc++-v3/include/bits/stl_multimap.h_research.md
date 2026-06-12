# Research: sources/gcc/libstdc++-v3/include/bits/stl_multimap.h

## Purpose
`bits/stl_multimap.h` implements `std::multimap`, the ordered associative container that allows equivalent keys. Structurally it mirrors `std::map`, but all key-bearing modifiers and merges route through "equal" tree operations rather than "unique" ones, so duplicate keys are preserved instead of rejected.

## Important APIs/Data Structures
- `std::multimap<_Key, _Tp, _Compare, _Alloc>`: the public container over `std::pair<const _Key, _Tp>`.
- `value_compare`: wrapper around `key_compare` that compares full pairs by `first`.
- `_Rep_type`: `_Rb_tree<key_type, value_type, _Select1st<value_type>, key_compare, _Pair_alloc_type>`, identical in storage shape to `map`.
- `_M_t`: the backing red-black tree. The distinguishing behavior of `multimap` comes from which `_Rb_tree` member functions are called.
- Optional `node_type` support in C++17+ provides node extraction/reinsertion without value copies.

## Control Flow
- Constructors initialize `_M_t` and bulk-load ranges or initializer lists with `_M_insert_range_equal`, explicitly preserving the equivalent-key policy.
- `emplace`, `emplace_hint`, `insert`, and hinted insert overloads all forward to `_M_t._M_emplace_equal`, `_M_emplace_hint_equal`, `_M_insert_equal`, or `_M_insert_equal_`. There is no duplicate-key precheck layer like `map` has.
- Range insertion iterates or delegates directly into `_M_insert_range_equal`, so every element is inserted even if keys already exist.
- C++17 node extraction and reinsertion use `_M_t.extract`, `_M_reinsert_node_equal`, and `_M_reinsert_node_hint_equal`.
- Merge uses `_Rb_tree_merge_helper` to reach another `multimap` or `map`'s underlying tree, then calls `_M_t._M_merge_equal`, allowing all incoming keys to be retained in destination order according to tree policy.
- Lookup operations (`find`, `count`, `contains`, `lower_bound`, `upper_bound`, `equal_range`) are direct tree delegates. The important semantic difference is that `count` and `equal_range` may span multiple equivalent nodes.
- Erasure by key delegates to `_M_t.erase(__x)`, which removes all nodes equivalent to the key rather than at most one.

## Dependencies
- Includes `bits/concept_check.h`, plus `initializer_list` in C++11+ and `bits/ranges_base.h` for C++23 range support.
- Like `map`, it depends on `_Rb_tree`, `_Select1st`, allocator rebinding utilities, debug assertions, and feature macros supplied by adjacent libstdc++ headers.
- The header assumes `<map>` has already pulled in the actual tree implementation.

## Integration Points
- `<map>` exposes `multimap` to users and supplies the tree machinery this file wraps.
- `map` is forward-declared and integrated through merge overloads, allowing promotion of unique-key container contents into an equivalent-key container.
- Transparent comparator support integrates via `_M_t._M_find_tr`, `_M_count_tr`, `_M_lower_bound_tr`, `_M_upper_bound_tr`, and `_M_equal_range_tr`.
- Node-handle APIs align with the rest of the ordered associative container family, enabling structural movement of tree nodes across compatible instances.

## Risks
- The biggest semantic hazard is accidentally calling a `_unique` tree primitive from `multimap` code. This file exists largely to maintain the equal-key policy consistently at every modifier entry point.
- Merge and key-based erase have broader effect than in `map`; changes can silently alter multiplicity behavior, iterator stability expectations, or equal-range boundaries.
- As with `map`, correctness depends on strict weak ordering from the comparator and stable `_Rb_tree` invariants.
- Feature branching across language modes can create mismatches between basic insertion, heterogeneous lookup, node-handle APIs, and ranges support.

## Test/Build Signals
- The file uses allocator/value-type `static_assert`s and concept checks similar to `map`, giving early build failures for bad template arguments.
- Behaviorally important tests include preserving multiple equal keys across insert/emplace, `equal_range` span correctness, `count` returning multiplicity, merge from `map` into `multimap`, and erase-by-key removing all equivalents.
- C++17+ and C++23+ builds are meaningful signals because node extraction and `insert_range` introduce extra code paths not present in earlier modes.
- Since implementation is mostly delegation, regressions often show up only when several operations interact, especially duplicate insertions plus merge/erase sequences.
