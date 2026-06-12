# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/partial_sort.h
## Purpose
Implements C++03 `std::partial_sort`.
## Important APIs/Data Structures
- `std::partial_sort` public overloads.
- internal `std::__partial_sort` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__comp`, `__comp_ref_type`, `__config`, `__debug_randomize_range`, `__debug_utils`, `__first`, `__i`, `__iterator`, `__last`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch.

## Control Flow
It builds a heap over `[first, middle)`, scans the remaining range replacing the heap top when a smaller candidate is found, then sorts the heap to leave the selected prefix ordered.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/comp_ref_type.h`, `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__algorithm/make_heap.h`, `__cxx03/__algorithm/sift_down.h`, `__cxx03/__algorithm/sort_heap.h`, `__cxx03/__config`, `__cxx03/__debug_utils/randomize_range.h`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__type_traits/is_assignable.h`, `__cxx03/__type_traits/is_constructible.h`, `__cxx03/__utility/move.h`, `__cxx03/__undef_macros`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Participates in the heap algorithm cluster used by sorting and priority-queue style operations.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Move/swap operations can expose exception-safety or proxy-iterator behavior differences.
- Heap algorithms assume random-access iterator arithmetic and valid heap-prefix boundaries.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Debug/hardening builds are relevant because this file contains assertion or debug-randomization behavior.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
