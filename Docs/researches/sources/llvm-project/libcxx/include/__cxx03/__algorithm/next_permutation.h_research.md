# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/next_permutation.h
## Purpose
Implements C++03 `std::next_permutation`.
## Important APIs/Data Structures
- `std::next_permutation` public overloads.
- internal `std::__next_permutation` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__comp`, `__comp_ref_type`, `__config`, `__first`, `__i`, `__ip1`, `__iterator`, `__j`, `__last`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch; `std::pair` return values for internal state or public multi-result algorithms.

## Control Flow
The algorithm scans from the right to find the pivot where an ascending successor exists, swaps it with the rightmost greater element, reverses the suffix, and returns true. If no pivot exists, it reverses the whole range and returns false.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/comp_ref_type.h`, `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__algorithm/reverse.h`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__utility/move.h`, `__cxx03/__utility/pair.h`, `__cxx03/__undef_macros`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Included by the C++03 algorithm header set to provide the standard algorithm surface and internal helper reuse.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Move/swap operations can expose exception-safety or proxy-iterator behavior differences.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
