# Research: sources/gcc/libstdc++-v3/include/debug/multiset.h

## Purpose
This header implements the debug-mode version of `std::multiset`. Its role is to mirror the standard API while instrumenting iterators and mutating operations so invalid range use, stale iterators, and ownership mistakes are detected in libstdc++ debug builds.

## Important APIs/Data Structures
`std::__debug::multiset` combines the normal `_GLIBCXX_STD_C::multiset` implementation with `__gnu_debug::_Safe_container<multiset, _Allocator, __gnu_debug::_Safe_node_sequence>`. Safe iterators are exposed through `__gnu_debug::_Safe_iterator<_Base_iterator, multiset>` and the const equivalent. `_Base_ref` is again a constructor disambiguation adapter. For C++17 builds, `node_type` is surfaced for extract/insert workflows.

## Control Flow
Construction and read-only traversal mostly forward to `_Base` and rewrap iterators with sequence tracking. Insert and emplace paths validate hints and ranges, then forward into the base tree. Erase by key computes `_Base::equal_range(__x)` and iterates across the entire matching span, invalidating each iterator before erasing it. Positional erase and extract first validate the iterator, then invalidate exactly the victim iterator through `_M_invalidate_if(_Equal(...))`. `swap` transfers tracked iterators using `_Safe::_M_swap` before exchanging the underlying multisets. `clear` invalidates all tracked iterators up front, then clears the base container.

## Dependencies
The file directly depends on `debug/safe_sequence.h`, `debug/safe_container.h`, `debug/safe_iterator.h`, and `bits/stl_pair.h`. Through those headers it also uses debug range checking, distance traits, and sequence invalidation helpers. Optional code paths are enabled by macros for transparent lookup and erasure, node handles, and range construction.

## Integration Points
This type sits on the same ordered-node debug infrastructure as `set` and the map wrappers. It depends on `_Safe_node_sequence` rather than plain `_Safe_sequence`, reflecting node-based iterator stability. Constructor and range insert logic use `__gnu_debug::__base` and `__gnu_debug::__unsafe` to pass through the underlying iterators when a validated range allows it.

## Risks
As with `multimap`, duplicate-key semantics widen the invalidation surface. Any discrepancy between the victim range found by the base container and the iterators invalidated by the wrapper could create latent stale iterator bugs. The file also duplicates a large amount of wrapper logic across language modes, so compatibility drift is a maintenance risk.

## Test/Build Signals
The header shows explicit support splits for pre-C++11, C++14 heterogeneous lookup, C++17 node handles, and C++23 range-based construction. Heavy use of `__glibcxx_check_*` macros and `_M_invalidate_if` is a strong signal that tests should run with `_GLIBCXX_DEBUG` enabled. Build success depends on matching contracts between the base multiset iterator types and the safe-iterator wrapper templates.
