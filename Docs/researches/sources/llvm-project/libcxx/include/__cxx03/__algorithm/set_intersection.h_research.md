# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/set_intersection.h
## Purpose
Implements C++03 `std::set_intersection` for sorted ranges, including an optimized one-sided lower-bound strategy.
## Important APIs/Data Structures
- `std::set_intersection` public overloads.
- internal `std::__set_intersection` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__comp`, `__comp_ref_type`, `__config`, `__first1`, `__first1_next`, `__first2`, `__first2_next`, `__functional`, `__identity`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch.

## Control Flow
The implementation advances through both ranges, emits equal elements once, and skips ahead with lower-bound style searches for some iterator-category combinations. It returns structured internal input/output positions before public wrappers expose only the output.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/comp_ref_type.h`, `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__algorithm/lower_bound.h`, `__cxx03/__config`, `__cxx03/__functional/identity.h`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__iterator/next.h`, `__cxx03/__type_traits/is_same.h`, `__cxx03/__utility/move.h`, `__cxx03/__utility/swap.h`, `__cxx03/__undef_macros`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Feeds other sorted-range/search algorithms that reuse its boundary-finding semantics.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Move/swap operations can expose exception-safety or proxy-iterator behavior differences.
- Callers must provide ranges sorted according to the same comparator used by the algorithm.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
