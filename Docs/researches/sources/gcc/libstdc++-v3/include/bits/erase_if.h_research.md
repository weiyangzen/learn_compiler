# Research: sources/gcc/libstdc++-v3/include/bits/erase_if.h

## Purpose
This header centralizes internal helper algorithms for the non-member `erase_if` style operations used by standard containers. It provides shared implementations for sequence-like containers that can use remove/erase and node-based containers that must erase elements one by one.

## Important APIs/Data Structures
- `std::__detail::__erase_if(_Container&, _UnsafeContainer&, _Predicate)` implements the remove/erase pattern.
- `std::__detail::__erase_nodes_if(_Container&, _UnsafeContainer&, _Predicate)` implements iterative node erasure.
- Both return `typename _Container::size_type`, reporting how many elements were removed.
- `_UnsafeContainer` represents the view used by the algorithm, allowing wrappers or debug iterators to separate the erase target from the iteration facade.

## Control Flow
1. `__erase_if` records the original size, runs `std::__remove_if` over the unsafe iteration range, and checks whether any elements were moved to the tail.
2. If removals occurred, it erases `[removed, end)` from the safe container using `__niter_wrap` to translate the iterator back to the container’s iterator domain.
3. `__erase_nodes_if` instead walks the range manually; when the predicate matches, it calls `erase` on the owning container and continues from the returned iterator.
4. Both helpers return zero when nothing matched, otherwise the number of removed elements.

## Dependencies
- Includes `bits/c++config.h` and `bits/stl_algobase.h`.
- Depends on `std::__remove_if`, `std::move`, and `__niter_wrap`.
- Enabled only for `__cplusplus >= 201402L`, matching the library’s intended consumers.

## Integration Points
- Shared by C++17 container headers and Library Fundamentals v2 code according to the file comment.
- Abstracts over container families: contiguous or sequence containers can use `__erase_if`, while associative/node containers can use `__erase_nodes_if`.
- Keeps `erase_if` semantics consistent across containers without duplicating the common loops in every header.

## Risks
- `__erase_if` assumes the unsafe iteration view and the safe erase target remain aligned enough for `__niter_wrap` to reconstruct the correct iterator.
- Predicate side effects or invalid iterator assumptions in callers could still break correctness, especially for debug or wrapped iterators.
- The remove/erase path is only suitable for containers with stable erase semantics matching the algorithm; using the wrong helper on the wrong container class would be incorrect.

## Test/Build Signals
- Functional signals come from container `erase_if` tests for `vector`, `deque`, `string`, and node-based containers using removal counts and resulting contents.
- Because these helpers are tiny and inline, widespread container test coverage is more important than isolated unit tests.
