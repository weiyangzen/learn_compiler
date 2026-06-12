# Research: sources/gcc/libstdc++-v3/include/debug/safe_sequence.h

## Purpose
This header builds reusable sequence-level invalidation policies on top of `safe_base.h`. It gives concrete debug containers a CRTP mixin for invalidating or transferring attached iterators and provides a specialized node-sequence policy for containers whose end iterators can remain valid across many mutations.

## Important APIs/Data Structures
Key helper predicates are `_Not_equal_to`, `_Equal_to`, and `_After_nth_from`. The main templates are `__gnu_debug::_Safe_sequence<_Sequence>` and `__gnu_debug::_Safe_node_sequence<_Sequence>`. `_Safe_sequence` declares `_M_invalidate_if` and `_M_transfer_from_if` for selective iterator management. `_Safe_node_sequence` overrides `_M_invalidate_all` so that iterators equal to the base container’s `end()` are preserved during blanket invalidation.

## Control Flow
`_Safe_sequence::_M_invalidate_if` is the general entry point: concrete container wrappers call it with a predicate over underlying iterators, and the function delegates to `_M_invalidate_if_impl` unless in constant evaluation. `_M_transfer_from_if` moves matching iterators from one sequence’s ownership lists to another, enabling operations such as splice-like transfers in other debug containers. `_Safe_node_sequence::_M_invalidate_all` differs from the base version by constructing a predicate that invalidates every iterator except those equal to the current base `end()`, aligning debug behavior with node-based iterator stability expectations.

## Dependencies
The header directly includes `debug/assertions.h`, `debug/macros.h`, `debug/functions.h`, and `debug/safe_base.h`. It also ends with `debug/safe_sequence.tcc`, which contains the iterator-list traversal implementations for invalidation and transfer.

## Integration Points
Ordered debug containers such as `debug/map.h`, `debug/set.h`, `debug/multimap.h`, and `debug/multiset.h` inherit through `_Safe_node_sequence` so they can preserve end iterators more faithfully. Other debug containers can use `_Safe_sequence` directly when full invalidation is appropriate. The helper predicates are also reused by the container wrappers to express victim-selection logic compactly.

## Risks
Predicate-driven invalidation is powerful but fragile: callers must formulate predicates over underlying iterators correctly or the wrong iterators will survive. `_Safe_node_sequence` intentionally deviates from the default “invalidate everything” policy, so misuse on non-node-based containers would hide real invalidations.

## Test/Build Signals
The file’s structure shows a split between inline policy declarations and out-of-line list traversal in `safe_sequence.tcc`. There are explicit constexpr branches and move/copy assignment behaviors for C++11 and later. Useful tests should distinguish node-based versus non-node-based invalidation behavior, especially around end iterators and selective victim predicates.
