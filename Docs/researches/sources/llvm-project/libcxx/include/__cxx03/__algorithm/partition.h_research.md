# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/partition.h
## Purpose
Implements C++03 `std::partition` for forward and bidirectional iterators.
## Important APIs/Data Structures
- `std::partition` public overloads.
- internal `std::__partition` or helper overloads where present.
- Notable local/internal symbols: `__algorithm`, `__config`, `__first`, `__iter_category`, `__iterator`, `__last`, `__original_last`, `__p`, `__partition`, `__partition_impl`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch; `std::pair` return values for internal state or public multi-result algorithms.

## Control Flow
Forward partition finds the first false element and swaps later true elements into that position. Bidirectional partition moves two cursors inward, swapping misplaced false/true elements until they cross.
## Dependencies
- Direct includes: `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__utility/move.h`, `__cxx03/__utility/pair.h`, `__cxx03/__undef_macros`.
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
