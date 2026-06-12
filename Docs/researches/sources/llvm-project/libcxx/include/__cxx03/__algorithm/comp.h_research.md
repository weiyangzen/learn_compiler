# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/comp.h
## Purpose
Defines small comparison function objects used by algorithm defaults.
## Important APIs/Data Structures
- `std::__equal_to`, `std::__less`, comparator helper function objects.
- Notable local/internal symbols: `__config`, `__desugars_to_v`, `__equal_tag`, `__equal_to`, `__less`, `__less_tag`, `__lhs`, `__rhs`, `__type_traits`, `__x`.
- Key implementation traits: template iterator/predicate parameters with libc++ visibility macros.

## Control Flow
`__equal_to`, `__less`, and related transparent comparators implement forwarding call operators. Algorithms include this header to avoid depending on heavier public functional machinery for default comparisons.
## Dependencies
- Direct includes: `__cxx03/__config`, `__cxx03/__type_traits/desugars_to.h`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Acts as infrastructure for multiple sibling algorithm headers rather than a standalone public algorithm only.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Primary risk is preserving standard algorithm edge cases: empty ranges, singleton ranges, proxy references, and predicate side effects.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
