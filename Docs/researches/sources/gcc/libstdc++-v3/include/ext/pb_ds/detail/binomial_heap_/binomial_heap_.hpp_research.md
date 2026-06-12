# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binomial_heap_/binomial_heap_.hpp

## Purpose
- Defines the thin public binomial-heap facade that inherits almost all implementation from `binomial_heap_base`.

## Important APIs/Data Structures
- The class exports value, iterator, comparator, and allocator typedefs and declares the small lifetime and debug interface implemented by sibling headers.
- Important data and operational behavior live in `base_type`, especially the root list and node representation.

## Control Flow
- The facade mainly re-exposes base-type aliases and includes the constructor and debug implementation headers.

## Dependencies
- Built on the left-child/next-sibling heap base, allocator rebinding, and comparator callbacks inherited through `base_type`.
- Debug validation relies on `_GLIBCXX_DEBUG` assertions and the structural helpers supplied by `left_child_next_sibling_heap_`.

## Integration Points
- These headers collectively implement pb_ds binomial heap containers, with the public facade in `binomial_heap_.hpp` delegating almost all behavior to `binomial_heap_base_`.
- Split/join, erase, and modify operations all depend on the shared node representation and the cached `m_p_max` maximum pointer.

## Risks
- Because behavior is delegated, the facade has little local logic, but any mismatch between its public typedefs and base behavior would confuse downstream heap users.

## Test/Build Signals
- The build signal is successful template inclusion into pb_ds heap containers; there is no standalone translation unit here.
- Debug-mode `assert_valid` checks for degree ordering, subtree sizes, and maximum tracking are the strongest local regression signal.
