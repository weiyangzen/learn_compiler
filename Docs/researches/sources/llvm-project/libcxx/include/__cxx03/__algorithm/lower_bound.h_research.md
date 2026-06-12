# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/lower_bound.h
## Purpose
Implements C++03 `std::lower_bound` and internal lower-bound variants.
## Important APIs/Data Structures
- `std::lower_bound` public overloads.
- internal `std::__lower_bound` or helper overloads where present.
- Notable local/internal symbols: `__advance_to`, `__algorithm`, `__comp`, `__config`, `__dist`, `__first`, `__functional`, `__half_positive`, `__identity`, `__invoke`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch.

## Control Flow
The bisecting implementation repeatedly halves a known length and narrows the search based on comparator/projection results. A one-sided variant advances exponentially for non-random-access ranges before bisecting a smaller window.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/half_positive.h`, `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__config`, `__cxx03/__functional/identity.h`, `__cxx03/__iterator/advance.h`, `__cxx03/__iterator/distance.h`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__type_traits/invoke.h`, `__cxx03/__type_traits/is_callable.h`, `__cxx03/__type_traits/remove_reference.h`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Feeds other sorted-range/search algorithms that reuse its boundary-finding semantics.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Callers must provide ranges sorted according to the same comparator used by the algorithm.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
