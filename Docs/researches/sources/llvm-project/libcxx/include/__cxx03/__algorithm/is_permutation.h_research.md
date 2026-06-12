# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/is_permutation.h
## Purpose
Implements C++03 `std::is_permutation` for comparing two ranges as multisets under a predicate.
## Important APIs/Data Structures
- `std::is_permutation` public overloads.
- internal `std::__is_permutation` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__c1`, `__c2`, `__config`, `__enable_if_t`, `__equal_to`, `__first1`, `__first2`, `__functional`, `__i`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch.

## Control Flow
The implementation skips an equal prefix, checks compatible lengths when iterator categories allow, then for each new value in the first remainder counts occurrences in both remainders. Any count mismatch returns false.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__config`, `__cxx03/__functional/identity.h`, `__cxx03/__iterator/distance.h`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__iterator/next.h`, `__cxx03/__type_traits/invoke.h`, `__cxx03/__type_traits/is_callable.h`, `__cxx03/__utility/move.h`, `__cxx03/__undef_macros`.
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
