# Research: sources/gcc/libstdc++-v3/include/debug/map.h

## Purpose
This header defines the GNU libstdc++ debug-mode wrapper for `std::map`. The wrapper preserves the ordered associative container API while adding iterator ownership tracking, precondition validation, and targeted iterator invalidation around mutating operations. It is meant to catch invalid iterator use in debug builds without changing the underlying tree implementation.

## Important APIs/Data Structures
`std::__debug::map` inherits from `_GLIBCXX_STD_C::map<_Key, _Tp, _Compare, _Allocator>` as `_Base` and from `__gnu_debug::_Safe_container<map, _Allocator, __gnu_debug::_Safe_node_sequence>` as `_Safe`. The public iterator types are `__gnu_debug::_Safe_iterator<_Base_iterator, map>` and `__gnu_debug::_Safe_iterator<_Base_const_iterator, map>`, which wrap the underlying red-black tree iterators. `_Base_ref` is a small disambiguation helper used to distinguish construction from a base container versus copy construction. For C++17 and later, `node_type` and `insert_return_type` expose node-handle integration while preserving debug iterator bookkeeping.

## Control Flow
Most read-only operations simply forward to `_Base` and wrap returned iterators in safe iterators bound to `this`. Mutating operations first validate iterator arguments with checks such as `__glibcxx_check_insert`, `__glibcxx_check_erase`, or range checks, then call `_Base`, then translate or invalidate tracked iterators. Single-element erasure and extraction invalidate matching iterators via `_M_invalidate_if(_Equal(...))`. `clear` invalidates all tracked iterators before clearing the base map. `swap` coordinates `_Safe::_M_swap(__x)` with `_Base::swap(__x)` so iterator ownership follows the logical container after exchange. Assignment from initializer list explicitly invalidates all iterators after delegating to the base.

## Dependencies
Direct dependencies are `debug/safe_sequence.h`, `debug/safe_container.h`, `debug/safe_iterator.h`, and `bits/stl_pair.h`. Behavior also depends on debug assertion macros and helper functions pulled transitively through the safe-iterator stack. Feature-gated blocks rely on libstdc++ configuration macros for C++14 heterogeneous lookup, C++17 node handles and `try_emplace`/`insert_or_assign`, and C++23 range construction.

## Integration Points
This class is one of the ordered associative debug containers built on the `_Safe_node_sequence` model. It integrates tightly with `_Safe_iterator` attachment/invalidation rules and with allocator-aware move/swap behavior in `_Safe_container`. It also bridges to non-debug code through `__gnu_debug::__base` and `__gnu_debug::__unsafe` during range construction and insertion, allowing safe iterators to interoperate with the underlying standard container implementation.

## Risks
Correctness depends on the wrapper invalidating exactly the iterators affected by each mutation. Node-based containers intentionally preserve past-the-end iterators more often than sequence containers, so mistakes in `_Safe_node_sequence` assumptions would produce false positives or missed bugs. The feature-macro matrix is broad, which raises risk of behavior drift across language modes. Heterogeneous erase and insert paths also rely on comparison semantics that can erase or match more elements than a caller informally expects.

## Test/Build Signals
The file is header-only but includes `debug/safe_iterator.tcc` transitively through its dependencies, so template instantiation is part of the build signal. It has clear language-version branches for pre-C++11, C++14 lookup, C++17 node extraction/insertion, and C++23 ranges. Presence of `_GLIBCXX_DEBUG_VERIFY` and `__glibcxx_check_*` calls indicates it is meant to be exercised in libstdc++ debug mode rather than release mode. Successful builds need the surrounding debug support headers and the standard map implementation to agree on iterator and allocator contracts.
