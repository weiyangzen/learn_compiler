# Research: sources/gcc/libstdc++-v3/include/bits/stl_tree.h

## Purpose

This header is the core ordered-associative container engine for libstdc++. It implements the red-black tree used by `set`, `multiset`, `map`, and `multimap`, including node layout, iterators, balancing, allocation, lookup, insertion, erasure, node-handle extraction, merge, and internal verification.

## Important APIs and data structures

- Low-level node structures:
  - `_Rb_tree_node_base` stores color and parent/left/right pointers plus `minimum`/`maximum` helpers.
  - `_Rb_tree_node<_Val>` stores value payload via direct member or aligned storage depending on language mode.
  - `_Rb_tree_header` stores the sentinel header and node count.
- Iterator types:
  - `_Rb_tree_iterator<_Tp>` and `_Rb_tree_const_iterator<_Tp>`,
  - allocator-pointer-aware iterator variants inside `namespace __rb_tree` when fancy pointers are used.
- Rebalancing hooks:
  - `_Rb_tree_insert_and_rebalance`,
  - `_Rb_tree_rebalance_for_erase`,
  - allocator-pointer-aware implementations in `__rb_tree::_Node_traits`.
- Main container template:
  - `template<typename _Key, typename _Val, typename _KeyOfValue, typename _Compare, typename _Alloc> class _Rb_tree`.
- Internal helpers with important roles:
  - `_Reuse_or_alloc_node` for node recycling during move/copy assignment,
  - `_Alloc_node` for fresh allocation,
  - `_Auto_node` RAII wrapper for emplacement,
  - `_Rb_tree_impl` combining allocator, comparator, and header state.
- Public/internal tree APIs include:
  - insertion families: `_M_insert_unique`, `_M_insert_equal`, hinted versions, emplacement versions,
  - lookup families: `find`, `count`, `lower_bound`, `upper_bound`, `equal_range`,
  - erase/clear,
  - node-handle extract/reinsert,
  - merge for compatible trees,
  - `__rb_verify` for invariant checking.

## Control flow

The tree operates through a few recurring flows.

- Tree state layout:
  - the header sentinel tracks root, leftmost, and rightmost nodes,
  - this enables constant-time `begin()` and efficient ordered traversal endpoints.
- Insertion flow:
  - locate an insertion point with `_M_get_insert_unique_pos`, `_M_get_insert_equal_pos`, or hinted variants,
  - create or stage a node through `_Alloc_node` or `_Auto_node`,
  - link and rebalance with `_Node_traits::_S_insert_and_rebalance`,
  - increment `_M_node_count`.
- Emplacement flow is exception-safe:
  - `_Auto_node` creates the node before structural mutation,
  - insertion only releases ownership if linking succeeds.
- Erase flow:
  - `_M_erase_aux` calls `_S_rebalance_for_erase`,
  - drops the detached node with `_M_drop_node`,
  - decrements `_M_node_count`.
- Lookup flow:
  - `find` is implemented as `lower_bound` followed by an equality check using the comparator,
  - bound operations walk left/right depending on comparator results,
  - transparent lookup variants repeat the same algorithms with heterogeneous key types.
- Move/copy flow:
  - equal-allocator moves can transfer header/root state cheaply,
  - non-equal allocator moves may clone values and optionally clear the source,
  - `_Reuse_or_alloc_node` lets assignment reuse existing nodes before allocating new ones.
- Node-handle flow:
  - `extract` rebalances the source tree and packages the detached node with allocator state,
  - reinsertion validates allocator compatibility and then relinks the node without reconstructing the value.
- Verification flow:
  - `__rb_verify` checks red-black color rules, ordering, black-height consistency, and leftmost/rightmost caches.

## Dependencies

- `<bits/stl_algobase.h>` for equality and lexicographical comparisons.
- `<bits/allocator.h>`, `<ext/alloc_traits.h>`, and `<bits/ptr_traits.h>` for node allocation and pointer adaptation.
- `<bits/stl_function.h>` and comparator infrastructure.
- `<bits/cpp_type_traits.h>` for internal trait logic.
- `<ext/aligned_buffer.h>` in C++11+ for aligned value storage.
- `<bits/node_handle.h>` when `__glibcxx_node_extract` is enabled.
- Major build-feature switches:
  - `_GLIBCXX_USE_ALLOC_PTR_FOR_RB_TREE`,
  - `__glibcxx_node_extract`,
  - `__glibcxx_generic_associative_lookup`,
  - `__glibcxx_associative_heterogeneous_insertion`,
  - `__glibcxx_associative_heterogeneous_erasure`.

## Integration points

- `stl_set.h` wraps this type directly, and the same engine is designed for map/multimap variants via `_KeyOfValue`.
- Node-handle extraction and merge interoperate with external container wrappers through `_Rb_tree_merge_helper`.
- Comparisons of public associative containers ultimately delegate to tree iterator traversal and tree relational operators here.
- Transparent comparators and heterogeneous key concepts connect this tree to modern associative lookup APIs.

## Risks

- This is a correctness-critical header: balancing, iterator validity, node ownership, allocator propagation, and ordering all converge here.
- There are two pointer models: raw pointers and allocator/fancy-pointer-aware internals. Changes must preserve both.
- Move/copy assignment logic is subtle, especially when allocators differ and node reuse is attempted.
- Node-handle extraction/merge paths require strict allocator compatibility and correct header/node-count maintenance.
- Hinted and heterogeneous insertion logic is dense and easy to regress because it mixes fast paths with correctness fallbacks.

## Test/build signals

- Numerous `_GLIBCXX_RESOLVE_LIB_DEFECTS` comments indicate standards conformance fixes are embedded in core algorithms.
- Debug assertions guard invalid erase/extract positions and allocator assumptions during node reinsertion.
- `__rb_verify()` is an explicit internal invariant checker and a strong signal that structural correctness is an expected validation path.
- Feature-gated APIs require broad build coverage:
  - pre/post C++11 allocation model differences,
  - transparent lookup,
  - node handles and merge,
  - C++23 heterogeneous erasure,
  - C++26 heterogeneous insertion.
- Because this file underpins multiple public containers, any build or test signal here has high blast radius.
