# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binomial_heap_base_/debug_fn_imps.hpp

## Purpose
- Validates root-degree ordering, subtree sizes, and cached maximum correctness for the binomial-heap base.

## Important APIs/Data Structures
- `assert_valid`, `assert_max`, and `assert_node_consistent`.
- Checks metadata against `degree(p_nd)` and `size_under_node(p_nd) == 1 << metadata`.

## Control Flow
- Validation first asks the generic heap base to validate pointer structure, then recursively checks that root degrees increase appropriately and that each child list decreases in degree as expected for binomial trees.

## Dependencies
- Built on the left-child/next-sibling heap base, allocator rebinding, and comparator callbacks inherited through `base_type`.
- Debug validation relies on `_GLIBCXX_DEBUG` assertions and the structural helpers supplied by `left_child_next_sibling_heap_`.

## Integration Points
- These headers collectively implement pb_ds binomial heap containers, with the public facade in `binomial_heap_.hpp` delegating almost all behavior to `binomial_heap_base_`.
- Split/join, erase, and modify operations all depend on the shared node representation and the cached `m_p_max` maximum pointer.

## Risks
- The size-versus-degree check assumes no overflow and exact powers of two, so metadata corruption is quickly exposed here.

## Test/Build Signals
- The build signal is successful template inclusion into pb_ds heap containers; there is no standalone translation unit here.
- Debug-mode `assert_valid` checks for degree ordering, subtree sizes, and maximum tracking are the strongest local regression signal.
