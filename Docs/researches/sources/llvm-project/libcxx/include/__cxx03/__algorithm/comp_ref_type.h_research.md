# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/comp_ref_type.h
## Purpose
Provides the comparator reference wrapper used internally by algorithms, with a debug mode that validates strict-weak-ordering assumptions.
## Important APIs/Data Structures
- `std::__comp_ref_type`, `std::__debug_less`.
- Notable local/internal symbols: `__assert`, `__c`, `__comp_`, `__comp_ref_type`, `__config`, `__debug_less`, `__do_compare_assert`, `__l`, `__r`, `__utility`.
- Key implementation traits: template iterator/predicate parameters with libc++ visibility macros.

## Control Flow
In normal builds `__comp_ref_type` aliases a comparator reference. In debug/hardening builds `__debug_less` stores the comparator and asserts if `comp(x,y)` and `comp(y,x)` are both true.
## Dependencies
- Direct includes: `__cxx03/__assert`, `__cxx03/__config`, `__cxx03/__utility/declval.h`.
- Uses libc++ configuration/ABI macros and `__undef_macros` cleanup where present, so macro hygiene is part of the dependency contract.

## Integration Points
- Acts as infrastructure for multiple sibling algorithm headers rather than a standalone public algorithm only.
- Public wrappers generally expose the standard `std::` algorithm name while internal helpers keep libc++ policy/projection/comparator plumbing available to sibling headers.

## Risks
- Comparator misuse can violate sorted/heap/permutation preconditions or trigger debug assertions.
- Because this is a libc++ C++03 header, changes must preserve ABI visibility annotations, template SFINAE constraints, and compatibility with older language modes.

## Test/Build Signals
- Compile signal: this header is guarded by its `_LIBCPP___CXX03___ALGORITHM_...` include guard, uses `_LIBCPP_BEGIN_NAMESPACE_STD`, and should remain self-contained with the listed support includes.
- Debug/hardening builds are relevant because this file contains assertion or debug-randomization behavior.
- Behavior tests should cover empty, singleton, boundary, comparator/predicate, and iterator-category-specific cases for this algorithm family.
