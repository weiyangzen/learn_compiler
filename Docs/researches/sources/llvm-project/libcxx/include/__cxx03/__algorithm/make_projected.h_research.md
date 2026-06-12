# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/make_projected.h
## Purpose
Builds projected predicate objects for algorithms that support projections internally.
## Important APIs/Data Structures
- `std::__make_projected`, `std::__projected`-style callable wrapper.
- Notable local/internal symbols: `__config`, `__decay_t`, `__enable_if_t`, `__functional`, `__invoke`, `__invoke_of`, `__is_identity`, `__lhs`, `__make_projected`, `__pred`.
- Key implementation traits: template iterator/predicate parameters with libc++ visibility macros.

## Control Flow
The helper either returns a lightweight composition object that invokes projection before predicate comparison or avoids wrapping when the projection is identity and the predicate can be used directly.
## Dependencies
- Direct includes: `__cxx03/__config`, `__cxx03/__functional/identity.h`, `__cxx03/__type_traits/decay.h`, `__cxx03/__type_traits/enable_if.h`, `__cxx03/__type_traits/integral_constant.h`, `__cxx03/__type_traits/invoke.h`, `__cxx03/__type_traits/is_member_pointer.h`, `__cxx03/__type_traits/is_same.h`, `__cxx03/__utility/declval.h`, `__cxx03/__utility/forward.h`.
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
