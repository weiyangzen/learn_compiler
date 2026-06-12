# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/sift_down.h
## Purpose
Provides heap sift-down primitives used by heap and partial-sort algorithms.
## Important APIs/Data Structures
- `std::__sift_down`, `std::__floyd_sift_down`.
- Notable local/internal symbols: `__algorithm`, `__assert`, `__child`, `__child_i`, `__comp`, `__config`, `__first`, `__floyd_sift_down`, `__hole`, `__iter_move`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch.

## Control Flow
`__sift_down` moves a top value down toward the larger child until the heap invariant is restored. `__floyd_sift_down` follows Floyd heap adjustment by moving the hole downward and returning the final hole iterator.
## Dependencies
- Direct includes: `__cxx03/__algorithm/iterator_operations.h`, `__cxx03/__assert`, `__cxx03/__config`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__utility/move.h`, `__cxx03/__undef_macros`.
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
