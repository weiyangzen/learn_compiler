# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/partition_copy.h
## Purpose
Implements C++03 `std::partition_copy`.
## Important APIs/Data Structures
- `std::partition_copy` public overloads.
- internal `std::__partition_copy` or helper overloads where present.
- Notable local/internal symbols: `__config`, `__first`, `__iterator`, `__last`, `__out_false`, `__out_true`, `__pred`, `__utility`.
- Key implementation traits: iterator category and difference-type dispatch; `std::pair` return values for internal state or public multi-result algorithms.

## Control Flow
The loop applies the predicate once per input element and writes the value either to the true output iterator or the false output iterator, returning both final outputs in a pair.
## Dependencies
- Direct includes: `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__utility/pair.h`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Shared by higher-level modifying algorithms and by segmented iterator containers through `copy_move_common.h`.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Primary risk is preserving standard algorithm edge cases: empty ranges, singleton ranges, proxy references, and predicate side effects.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
