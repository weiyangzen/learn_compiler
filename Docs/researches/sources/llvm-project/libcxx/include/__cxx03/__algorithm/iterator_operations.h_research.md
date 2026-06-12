# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/iterator_operations.h
## Purpose
Centralizes policy-based iterator operations used by libc++ algorithms.
## Important APIs/Data Structures
- `std::_IterOps`, `std::__advance_to`, `std::__iter_move`.
- Notable local/internal symbols: `__a`, `__advance_to`, `__algorithm`, `__assert`, `__b`, `__config`, `__count`, `__deref_t`, `__difference_type`, `__dist`.
- Key implementation traits: policy-based iterator operations through `_ClassicAlgPolicy`/`_IterOps`; iterator category and difference-type dispatch.

## Control Flow
`_IterOps` supplies wrappers for `advance`, `distance`, `next`, `prev`, `iter_swap`, and `__iter_move`. Additional helpers validate dereference reference types and advance one iterator toward another bounded by a sentinel.
## Dependencies
- Direct includes: `__cxx03/__algorithm/iter_swap.h`, `__cxx03/__assert`, `__cxx03/__config`, `__cxx03/__iterator/advance.h`, `__cxx03/__iterator/distance.h`, `__cxx03/__iterator/iterator_traits.h`, `__cxx03/__iterator/next.h`, `__cxx03/__iterator/prev.h`, `__cxx03/__type_traits/enable_if.h`, `__cxx03/__type_traits/is_reference.h`, `__cxx03/__type_traits/is_same.h`, `__cxx03/__type_traits/remove_cvref.h`, `__cxx03/__utility/declval.h`, `__cxx03/__utility/forward.h`, and 2 more local support headers.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Acts as infrastructure for multiple sibling algorithm headers rather than a standalone public algorithm only.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Move/swap operations can expose exception-safety or proxy-iterator behavior differences.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Debug/hardening builds are relevant because this file contains assertion or debug-randomization behavior.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
