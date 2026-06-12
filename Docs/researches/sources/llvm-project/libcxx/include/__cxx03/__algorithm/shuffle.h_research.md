# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/shuffle.h
## Purpose
Implements legacy `random_shuffle` support and C++03-compatible `std::shuffle` internals.
## Important APIs/Data Structures
- `std::shuffle` public overloads.
- internal `std::__shuffle` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__c_`, `__config`, `__d`, `__first`, `__g`, `__i`, `__inc_`, `__iterator`, `__last`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch.

## Control Flow
`__shuffle` performs a Fisher-Yates pass using `uniform_int_distribution` over `[0,i]` and policy iter_swap. Legacy random-shuffle helpers adapt random functions and the debug randomizer wrapper.
## Dependencies
- Direct includes: `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__random/uniform_int_distribution.h`, `__cxx03/__utility/forward.h`, `__cxx03/__utility/move.h`, `__cxx03/__utility/swap.h`, `__cxx03/cstddef`, `__cxx03/cstdint`, `__cxx03/__undef_macros`.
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
