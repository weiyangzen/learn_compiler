# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binomial_heap_base_/binomial_heap_base_.hpp

## Purpose
- Declares the core binomial-heap engine on top of the left-child/next-sibling heap representation.

## Important APIs/Data Structures
- Public operations include `push`, `modify`, `top`, `pop`, `erase`, `clear`, `erase_if`, `split`, and `join`; private helpers include `fix`, `insert_node`, `remove_parentless_node`, and `join(node_pointer, node_pointer)`.
- Important data structures are the root list, binomial-tree nodes inherited from `left_child_next_sibling_heap_`, and the cached maximum pointer `m_p_max`.

## Control Flow
- The class layers binomial-specific degree invariants, maximum caching, and merge logic on top of the generic left-child/next-sibling heap base.
- Implementation is split across sibling headers that each own one slice of the mutation or validation surface.

## Dependencies
- Built on the left-child/next-sibling heap base, allocator rebinding, and comparator callbacks inherited through `base_type`.
- Debug validation relies on `_GLIBCXX_DEBUG` assertions and the structural helpers supplied by `left_child_next_sibling_heap_`.

## Integration Points
- These headers collectively implement pb_ds binomial heap containers, with the public facade in `binomial_heap_.hpp` delegating almost all behavior to `binomial_heap_base_`.
- Split/join, erase, and modify operations all depend on the shared node representation and the cached `m_p_max` maximum pointer.

## Risks
- The base is responsible for subtle structural invariants such as root-degree ordering and correct parent or sibling reversal during joins; bugs here affect every binomial-heap operation.

## Test/Build Signals
- The build signal is successful template inclusion into pb_ds heap containers; there is no standalone translation unit here.
- Debug-mode `assert_valid` checks for degree ordering, subtree sizes, and maximum tracking are the strongest local regression signal.
