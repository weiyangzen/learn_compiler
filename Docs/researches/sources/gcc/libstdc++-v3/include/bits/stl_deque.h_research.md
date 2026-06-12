# Research: sources/gcc/libstdc++-v3/include/bits/stl_deque.h

## Purpose
`stl_deque.h` implements libstdc++'s `std::deque`, including its segmented iterator type, allocator-aware storage base, public container API, and the internal growth, insertion, erasure, and map-reallocation machinery needed for constant-time pushes and pops at both ends. The design is built around discontiguous fixed-size nodes managed through a central map of node pointers.

## Important APIs/Data Structures
`__deque_buf_size(size_t)` computes how many elements fit in a storage node based on element size and the ABI-sensitive `_GLIBCXX_DEQUE_BUF_SIZE` constant.

`_Deque_iterator<_Tp, _Ref, _Ptr>` is the critical data structure. It stores `_M_cur`, `_M_first`, `_M_last`, and `_M_node`, and implements random-access traversal across segmented nodes. Its arithmetic operators and `_M_set_node` hide the fact that deque storage is not contiguous.

`_Deque_base<_Tp, _Alloc>` owns allocator rebinding, map allocation, node allocation, and the core implementation record `_Deque_impl_data` with `_M_map`, `_M_map_size`, `_M_start`, and `_M_finish`. `_M_initialize_map`, `_M_create_nodes`, and `_M_destroy_nodes` establish and tear down the segmented layout.

The public `deque<_Tp, _Alloc>` builds on that base and exposes constructors, assignment, element access, iterators, `push_front`, `push_back`, `pop_front`, `pop_back`, insertion, erasure, range operations, `resize`, `shrink_to_fit`, and comparison helpers.

Important internal routines include `_M_range_initialize`, `_M_fill_initialize`, `_M_default_initialize`, `_M_assign_aux`, `_M_fill_assign`, `_M_push_front_aux`, `_M_push_back_aux`, `_M_pop_front_aux`, `_M_pop_back_aux`, `_M_fill_insert`, `_M_emplace_aux`, `_M_insert_aux`, `_M_erase`, `_M_erase_at_begin`, `_M_erase_at_end`, `_M_new_elements_at_front`, `_M_new_elements_at_back`, `_M_reserve_map_at_front`, `_M_reserve_map_at_back`, and `_M_reallocate_map`.

## Control Flow
Initialization begins in `_Deque_base::_M_initialize_map`, which computes how many nodes are needed, allocates the map, centers the active node range within that map, allocates the nodes through `_M_create_nodes`, and sets `_M_start` and `_M_finish` iterators to the correct boundaries. Even an empty deque keeps one node so start and finish remain nonsingular iterators.

Iterator traversal is where segmented storage becomes usable. Increment and decrement operators move within the current node until they hit `_M_last` or `_M_first`, then retarget `_M_node` and reset `_M_cur` into the adjacent node. Random-access arithmetic computes node offsets and intra-node offsets explicitly.

End insertions take the cheap path when there is spare space in the current edge node. `push_front` constructs just before `_M_start._M_cur` when possible; otherwise `_M_push_front_aux` allocates space at the front. `push_back` similarly constructs at `_M_finish._M_cur` unless the last slot is exhausted, in which case `_M_push_back_aux` expands the back. Pops mirror that logic, destroying in-place when the current node still has other elements or delegating to `_M_pop_front_aux`/`_M_pop_back_aux` when a node boundary must be crossed.

Middle insertion and erasure are more involved. `insert`, `emplace`, range insert, and fill insert eventually route into `_M_emplace_aux`, `_M_insert_aux`, or `_M_fill_insert`, where the implementation decides whether to shift elements toward the front or back and whether new nodes or map space must be reserved first. Erase operations compact surviving elements, destroy the vacated range, and release whole nodes when either end becomes unused.

Move assignment has multiple control paths based on allocator equality and propagation traits. If storage ownership can be transferred safely, the deque swaps or replaces its map wholesale. Otherwise it falls back to element-wise move assignment through `_M_assign_aux`.

## Dependencies
The file depends on iterator and concept infrastructure from `bits/stl_iterator_base_types.h`, `bits/stl_iterator_base_funcs.h`, and `bits/concept_check.h`, plus debug assertions from `debug/assertions.h`. In C++11 and later it also uses `bits/stl_uninitialized.h` for relocation traits and uninitialized algorithms. C++20/C++23 modes add `<compare>` and `bits/ranges_algobase.h` for three-way comparison and range-based APIs.

Algorithm integration is substantial. Construction, assignment, comparison, and range operations lean on generic algorithms such as `std::copy`, `std::fill`, `std::equal`, and `std::lexicographical_compare`, with `stl_algobase.h` providing deque-aware overload hooks.

## Integration Points
This header is the backend for `<deque>`, but it is also an integration point for the broader algorithm library. `stl_algobase.h` forward-declares `_Deque_iterator` and provides overloads so generic algorithms can operate efficiently on deque iterators despite segmented storage.

Allocator traits deeply influence behavior throughout the file. Copy/move construction, swap, move assignment, and destruction all depend on `_Alloc_traits` propagation and equality semantics.

Range-based C++23 APIs such as `assign_range`, `insert_range`, `prepend_range`, and `append_range` connect deque to the ranges library without changing the core segmented-storage model.

## Risks
Deque correctness depends on a dense set of invariants: map pointers must span the active nodes, iterators must always carry a dereferenceable `_M_cur` even for past-the-end, and start/finish must remain nonsingular. Violating any of those invariants can corrupt iteration or deallocation logic.

Node and map growth are especially sensitive. `_M_reserve_map_at_front`, `_M_reserve_map_at_back`, `_M_new_elements_at_front`, `_M_new_elements_at_back`, and `_M_reallocate_map` can invalidate internal node pointers and iterators, so exception safety and update ordering matter.

Segmented storage means generic assumptions about contiguous memory are invalid. Any accidental use of raw-pointer algorithms or relocation shortcuts outside the sanctioned integration hooks would be wrong.

Allocator-aware move assignment is another risk area. The file contains multiple fallback strategies because the correct behavior depends on allocator propagation and equality; mistakes there can leak nodes, double-free maps, or leave moved-from deques invalid.

## Test/Build Signals
This header has no standalone build target, but it is a high-traffic container implementation whose failures surface quickly when `<deque>` is compiled or instantiated.

Important build signals are the language-version branches for initializer lists, move semantics, three-way comparison, ranges, and `shrink_to_fit`. Macros such as `__cplusplus`, `__glibcxx_containers_ranges`, and `__cpp_lib_three_way_comparison` materially change the available code paths.

Runtime checking in debug builds comes from subscript validation, nonempty assertions, and checked iterator behavior. Useful behavioral coverage should stress cross-node iterator arithmetic, repeated front/back growth and shrink cycles, middle insertion/erasure, allocator-propagation move assignment, and comparisons between deques with different internal node boundaries but equal logical contents.
