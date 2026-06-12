# Research: sources/gcc/libstdc++-v3/include/bits/forward_list.h

## Purpose
This header implements `std::forward_list`, libstdc++’s singly linked standard sequence container. It defines node layout, iterators, allocator-aware storage management, range-enabled constructors/modifiers, and forward-list-specific algorithms such as splice, merge, sort, unique, and reverse.

## Important APIs/Data Structures
- Core node types:
  - `_Fwd_list_node_base` with `_M_next`, `_M_transfer_after`, and `_M_reverse_after`.
  - `_Fwd_list_node<_Tp>` with aligned value storage and `_M_valptr()`.
- Iterator types:
  - `_Fwd_list_iterator<_Tp>`
  - `_Fwd_list_const_iterator<_Tp>`
- Storage base:
  - `_Fwd_list_base<_Tp, _Alloc>`
  - `_Fwd_list_impl` stores the rebound node allocator and sentinel head node.
- Public container:
  - `forward_list<_Tp, _Alloc>`
- Important internal helpers:
  - `_M_create_node`, `_M_destroy_node`, `_M_insert_after`, `_M_erase_after`
  - `_M_range_initialize`, `_M_fill_initialize`, `_M_default_initialize`
  - `_M_splice_after`, `_M_default_insert_after`
- Public operations highlighted in this header include `before_begin`, `insert_after`, `erase_after`, `prepend_range`, `insert_range_after`, `splice_after`, `remove`, `remove_if`, `unique`, `merge`, `sort`, `resize`, `reverse`, and `swap`.

## Control Flow
1. The container owns a sentinel head node in `_Fwd_list_impl`; the first real node is always `head._M_next`.
2. Construction paths build nodes sequentially after the sentinel using `_M_create_node`, whether from counts, iterators, initializer lists, copy construction, or C++23 ranges.
3. Mutation after a position is constant-time because insertion and erasure only relink `_M_next` pointers around the target nodes.
4. Bulk range helpers like `prepend_range` and `insert_range_after` first materialize a temporary `forward_list` and then splice its node chain into the destination, preserving strong rollback behavior on construction failure.
5. `splice_after` delegates to `_M_splice_after`, which ultimately relies on `_Fwd_list_node_base::_M_transfer_after` to relink node subranges without element moves.
6. `reverse` is a pure pointer algorithm via `_M_reverse_after`, while `merge`, `sort`, `remove_if`, `unique`, and `resize` are declared here and rely on the same node/allocator infrastructure.
7. Destruction and `clear` erase from the sentinel forward through `_M_erase_after`, invoking `_M_destroy_node` for each removed node.

## Dependencies
- Includes iterator, algorithm, allocator, pointer-traits, aligned-buffer, and debug-assertion internals from libstdc++.
- Uses `__gnu_cxx::__alloc_traits`, `std::__allocate_guarded_obj`, `__alloc_rebind`, `std::__to_address`, and allocator propagation helpers.
- Optionally includes ranges support headers when `__glibcxx_containers_ranges` is enabled.

## Integration Points
- Backing implementation for the public `<forward_list>` header.
- Integrates closely with allocator traits, fancy-pointer support, deduction guides, and comparison operators.
- C++23 range-aware entry points (`from_range` constructor, `assign_range`, `prepend_range`, `insert_range_after`) connect it to the ranges library.
- ABI-compatibility comments show it retains some deprecated internal members so old explicit instantiations still link.

## Risks
- Singly linked structure means many algorithms depend on “iterator before the element” semantics; off-by-one mistakes in splice/erase logic are easy and serious.
- Fancy-pointer support and the `_GLIBCXX_USE_ALLOC_PTR_FOR_FWD_LIST` configuration add complexity to node allocation, deallocation, and destruction.
- Allocator equality changes move semantics: some move operations can relink nodes directly, while others must individually move elements.
- The header carries ABI-preservation code and conditional range support, so edits can affect both old binaries and newer language-mode features.

## Test/Build Signals
- Broad container conformance tests are the main signal: construction, iteration, exception safety, allocator propagation, splice, merge, sort, remove/unique, and comparisons.
- Range-specific tests for `from_range`, `assign_range`, `prepend_range`, and `insert_range_after` are important in C++23 mode.
- Debug builds and fancy-pointer allocator tests are especially valuable because many subtle branches exist only under those configurations.
