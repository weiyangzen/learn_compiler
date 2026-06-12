# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/is_sorted_until.h
## Purpose
Implements C++03 `std::is_sorted_until`.
## Important APIs/Data Structures
- `std::is_sorted_until` public overloads.
- internal `std::__is_sorted_until` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__comp`, `__comp_ref_type`, `__config`, `__first`, `__i`, `__is_sorted_until`, `__iterator`, `__last`, `__less`.
- Key implementation traits: iterator category and difference-type dispatch.

## Control Flow
The algorithm compares each element with its predecessor and returns the first iterator where the current element compares less than the previous one. Empty and singleton ranges return the end.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/comp_ref_type.h`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Included by the C++03 algorithm header set to provide the standard algorithm surface and internal helper reuse.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Callers must provide ranges sorted according to the same comparator used by the algorithm.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
