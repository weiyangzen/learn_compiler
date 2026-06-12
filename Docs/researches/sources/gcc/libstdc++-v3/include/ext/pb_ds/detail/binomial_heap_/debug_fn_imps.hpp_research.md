# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binomial_heap_/debug_fn_imps.hpp

## Purpose
- Bridges public binomial-heap debug validation to the stricter base-class validator.

## Important APIs/Data Structures
- `assert_valid(const char*, int) const`.

## Control Flow
- The method forwards to `base_type::assert_valid(true, ...)`, requesting strict binomial-degree ordering rather than the looser merged-root-list checks used internally during some transformations.

## Dependencies
- Built on the left-child/next-sibling heap base, allocator rebinding, and comparator callbacks inherited through `base_type`.
- Debug validation relies on `_GLIBCXX_DEBUG` assertions and the structural helpers supplied by `left_child_next_sibling_heap_`.

## Integration Points
- These headers collectively implement pb_ds binomial heap containers, with the public facade in `binomial_heap_.hpp` delegating almost all behavior to `binomial_heap_base_`.
- Split/join, erase, and modify operations all depend on the shared node representation and the cached `m_p_max` maximum pointer.

## Risks
- The chosen `strictly_binomial` flag determines whether adjacent equal degrees are considered valid, so it encodes an important container-level contract.

## Test/Build Signals
- The build signal is successful template inclusion into pb_ds heap containers; there is no standalone translation unit here.
- Debug-mode `assert_valid` checks for degree ordering, subtree sizes, and maximum tracking are the strongest local regression signal.
