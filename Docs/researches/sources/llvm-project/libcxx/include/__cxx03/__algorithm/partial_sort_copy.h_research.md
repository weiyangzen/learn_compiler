# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/partial_sort_copy.h
## Purpose
Implements C++03 `std::partial_sort_copy`.
## Important APIs/Data Structures
- `std::partial_sort_copy` public overloads.
- internal `std::__partial_sort_copy` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__comp`, `__comp_ref_type`, `__config`, `__first`, `__functional`, `__identity`, `__invoke`, `__is_callable`, `__iterator`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch; `std::pair` return values for internal state or public multi-result algorithms.

## Control Flow
The algorithm fills the output buffer from input, heapifies the copied output range, scans remaining input replacing the heap top for better candidates, then sorts the heap and returns the output end reached.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/comp_ref_type.h`, `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__algorithm/make_heap.h`, `__cxx03/__algorithm/make_projected.h`, `__cxx03/__algorithm/sift_down.h`, `__cxx03/__algorithm/sort_heap.h`, `__cxx03/__config`, `__cxx03/__functional/identity.h`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__type_traits/invoke.h`, `__cxx03/__type_traits/is_callable.h`, `__cxx03/__utility/move.h`, `__cxx03/__utility/pair.h`, and 1 more local support headers.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Shared by higher-level modifying algorithms and by segmented iterator containers through `copy_move_common.h`.
- Participates in the heap algorithm cluster used by sorting and priority-queue style operations.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Move/swap operations can expose exception-safety or proxy-iterator behavior differences.
- Heap algorithms assume random-access iterator arithmetic and valid heap-prefix boundaries.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
