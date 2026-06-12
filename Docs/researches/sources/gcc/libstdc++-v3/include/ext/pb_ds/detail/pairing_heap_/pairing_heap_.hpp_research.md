# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pairing_heap_/pairing_heap_.hpp
## Purpose
Defines the pairing heap implementation class used by PBDS priority queues. It wraps a generic left-child/next-sibling heap base with pairing-heap-specific meld, removal, split, and join logic.

## Important APIs/Data Structures
The class inherits from `left_child_next_sibling_heap` and exposes `push`, `modify`, `top`, `pop`, `erase`, `erase_if`, `split`, and `join`.
Private helpers include `push_imp`, `join_node_children`, `forward_join`, `back_join`, and `remove_node`.
Core node state comes from the base class: root pointer plus left-child/next-sibling links.

## Control Flow
The wrapper follows the standard pairing-heap model. Single-node insertion is a meld with the root. Deletion removes a node and rebuilds a replacement heap from its children using the two-pass pairing strategy. Split and join operate by pruning or melding whole heap roots rather than array rebuilding.

## Dependencies
Depends on allocator/type utilities, the left-child/next-sibling heap base, and the implementation fragments for construction, debug checks, top, insertion, erasure, and split/join.

## Integration Points
Instantiated by `priority_queue_base_dispatch.hpp` for `pairing_heap_tag`. The base class supplies generic node ownership and some shared heap utilities, while this header binds them into the pairing-heap public contract.

## Risks
Heap correctness is deeply dependent on pointer discipline in the child/sibling representation. The wrapper also relies on the comparator being used consistently across push, modify, pop, and join. Since the file is header-only and macro-driven, signature drift between declarations and included implementation fragments would fail at compile time.

## Test/Build Signals
Primary signals are correct priority ordering under repeated meld-heavy workloads and clean `_GLIBCXX_DEBUG` validation. Since PBDS dispatch instantiates this header indirectly, successful tag-based `priority_queue` builds are also an integration signal.
