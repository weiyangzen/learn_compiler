# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/is_heap_until.h
## Purpose
Implements C++03 `std::is_heap_until`.
## Important APIs/Data Structures
- `std::is_heap_until` public overloads.
- internal `std::__is_heap_until` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__c`, `__comp`, `__comp_ref_type`, `__config`, `__cp`, `__first`, `__is_heap_until`, `__iterator`, `__last`.
- Key implementation traits: iterator category and difference-type dispatch.

## Control Flow
The algorithm walks child indices from left to right, compares each child against its parent, and returns the first child that violates the heap comparator relation. If none violate, it returns the end.
## Dependencies
- Direct includes: `__cxx03/__algorithm/comp.h`, `__cxx03/__algorithm/comp_ref_type.h`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Participates in the heap algorithm cluster used by sorting and priority-queue style operations.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Heap algorithms assume random-access iterator arithmetic and valid heap-prefix boundaries.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
