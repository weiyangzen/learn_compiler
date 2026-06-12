# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/lexicographical_compare.h
## Purpose
Implements C++03 `std::lexicographical_compare`.
## Important APIs/Data Structures
- `std::lexicographical_compare` public overloads.
- internal `std::__lexicographical_compare` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__comp`, `__comp_ref_type`, `__config`, `__first1`, `__first2`, `__iterator`, `__last1`, `__last2`, `__less`.
- Key implementation traits: iterator category and difference-type dispatch.

## Control Flow
The loop compares corresponding elements in order. It returns true when the first range has a smaller element first, false when the second has a smaller element first, and otherwise decides by which range ends first.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/comp_ref_type.h`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Included by the C++03 algorithm header set to provide the standard algorithm surface and internal helper reuse.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
