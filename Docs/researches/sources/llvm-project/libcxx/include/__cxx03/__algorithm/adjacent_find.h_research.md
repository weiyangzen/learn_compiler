# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/adjacent_find.h
## Purpose
Implements C++03 `std::adjacent_find`, returning the first iterator whose value and successor compare equal under a binary predicate or `__equal_to`.
## Important APIs/Data Structures
- `std::adjacent_find` public overloads.
- internal `std::__adjacent_find` or helper overloads where present.
- Notable local/internal symbols: `__adjacent_find`, `__algorithm`, `__config`, `__equal_to`, `__first`, `__i`, `__iterator`, `__last`, `__pred`, `__undef_macros`.
- Key implementation traits: iterator category and difference-type dispatch.

## Control Flow
`__adjacent_find` guards the empty range, walks a trailing/current pair, compares adjacent dereferences, and returns either the first matching iterator or `__last`. Public overloads forward through `_ClassicAlgPolicy` and default to `__equal_to`.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__utility/move.h`, `__cxx03/__undef_macros`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Included by the C++03 algorithm header set to provide the standard algorithm surface and internal helper reuse.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Move/swap operations can expose exception-safety or proxy-iterator behavior differences.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
