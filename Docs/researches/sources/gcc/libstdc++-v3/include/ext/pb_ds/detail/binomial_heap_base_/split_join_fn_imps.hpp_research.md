# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binomial_heap_base_/split_join_fn_imps.hpp

## Purpose
- Implements predicate-based splitting and heap joining for the binomial-heap base, including root-list merging by degree.

## Important APIs/Data Structures
- `split`, `join(PB_DS_CLASS_C_DEC&)`, and the private `join(node_pointer, node_pointer) const`.
- Uses temporary linked-list forms, `fix`, and manual reversal of `m_p_next_sibling` versus `m_p_prev_or_parent` links.

## Control Flow
- `split` prunes matching nodes into the destination heap, rebuilds both root lists into valid binomial heaps, and resets cached maxima.
- Container join reverses the donor root-link direction expected by the internal merge helper, merges both sorted root lists by degree, and then consolidates equal-degree roots through `fix`.

## Dependencies
- Built on the left-child/next-sibling heap base, allocator rebinding, and comparator callbacks inherited through `base_type`.
- Debug validation relies on `_GLIBCXX_DEBUG` assertions and the structural helpers supplied by `left_child_next_sibling_heap_`.

## Integration Points
- These headers collectively implement pb_ds binomial heap containers, with the public facade in `binomial_heap_.hpp` delegating almost all behavior to `binomial_heap_base_`.
- Split/join, erase, and modify operations all depend on the shared node representation and the cached `m_p_max` maximum pointer.

## Risks
- The pointer reversal step before join is easy to misuse because the donor root list temporarily changes interpretation of sibling and parent fields.
- Both split and join intentionally rebuild heaps from intermediate linked-list forms, so bugs can hide until later operations traverse the result.

## Test/Build Signals
- The build signal is successful template inclusion into pb_ds heap containers; there is no standalone translation unit here.
- Debug-mode `assert_valid` checks for degree ordering, subtree sizes, and maximum tracking are the strongest local regression signal.
