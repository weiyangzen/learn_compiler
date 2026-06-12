# Research: sources/gcc/libstdc++-v3/include/debug/multimap.h

## Purpose
This header provides the GNU debug-mode wrapper for `std::multimap`. It preserves the standard multimap interface but adds validation and iterator tracking so misuse of iterators, ranges, and container ownership can be detected during debug builds.

## Important APIs/Data Structures
`std::__debug::multimap` derives from the normal `_GLIBCXX_STD_C::multimap` as `_Base` and from `__gnu_debug::_Safe_container<multimap, _Allocator, __gnu_debug::_Safe_node_sequence>` as `_Safe`. Iterator exposure is mediated through `__gnu_debug::_Safe_iterator` wrappers over `_Base_iterator` and `_Base_const_iterator`. `_Base_ref` again exists to disambiguate construction from a base multimap. In C++17 mode, `node_type` support is present for node extraction and reinsertion, but unlike `map` there is no `insert_return_type` because duplicate keys are allowed and insert returns only a position iterator.

## Control Flow
Read-only operations are thin wrappers that return safe iterators bound to the current container. Mutations validate positions and ranges before delegating to `_Base`. Because equivalent keys are allowed, key-based erase walks the full `_Base::equal_range(__x)` span and invalidates each victim iterator individually before erasing it. Range erase similarly validates the range and invalidates every element in the span before calling the base erase. `extract(const key_type&)` finds one matching element and extracts it through the positional overload, matching the single-node-handle semantics. `swap` and `clear` coordinate base-container behavior with safe-container iterator ownership and invalidation.

## Dependencies
The file directly includes `debug/safe_sequence.h`, `debug/safe_container.h`, `debug/safe_iterator.h`, and `bits/stl_pair.h`. It depends transitively on debug assertions, helper distance logic, and iterator validity checks. Feature-gated code is controlled by libstdc++ macros for heterogeneous lookup and erasure, node extraction, and C++23 range constructors.

## Integration Points
`multimap` is part of the ordered-node debug container family alongside `map`, `set`, and `multiset`. It relies on `_Safe_node_sequence` semantics so non-erased iterators, especially end iterators, can survive some structural mutations. It also uses `__gnu_debug::__base` and `__gnu_debug::__unsafe` to bridge debug iterators into the underlying standard container during constructor and range-insert paths.

## Risks
Duplicate-key behavior creates extra invalidation complexity because key-based erase can remove multiple nodes. Any mismatch between the base container’s equivalence semantics and the wrapper’s invalidation walk would leave stale iterators attached or invalidate too broadly. The many feature guards also increase maintenance surface across standards and hosted/non-hosted builds.

## Test/Build Signals
The header is template-only and exercises the debug infrastructure through visible calls to `__glibcxx_check_insert`, `__glibcxx_check_erase`, and `_M_invalidate_if`. Language-mode branching is explicit for pre-C++11, C++14 transparent lookup, C++17 node handles, and C++23 range support. Successful use implies the surrounding debug `.tcc` implementations and the base multimap iterator behavior remain compatible.
