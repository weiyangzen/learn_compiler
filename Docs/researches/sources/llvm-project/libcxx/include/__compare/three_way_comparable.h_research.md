# Research: sources/llvm-project/libcxx/include/__compare/three_way_comparable.h

## Purpose
Defines `three_way_comparable`, `three_way_comparable_with`, and helper constraints tying equality, ordering, common references, and comparison category strength together.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `_Cat`, `_Up`, `__compares_as`, `three_way_comparable`, `three_way_comparable_with`.
- Configuration macros defined here include `_LIBCPP___COMPARE_THREE_WAY_COMPARABLE_H`.
- The header is 56 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The control flow is primarily overload-ranking and constraint dispatch. CPOs try stronger/custom comparisons first, then fall back to synthesized equality/less-than branches, while category types compare against the standard zero operand.

## Dependencies
- Direct listed/unlisted header dependencies are `<__compare/common_comparison_category.h>`, `<__compare/ordering.h>`, `<__concepts/common_reference_with.h>`, `<__concepts/comparison_common_type.h>`, `<__concepts/equality_comparable.h>`, `<__concepts/same_as.h>`, `<__concepts/totally_ordered.h>`, `<__config>`, `<__type_traits/common_reference.h>`, `<__type_traits/make_const_lvalue_ref.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers feed concepts, algorithms, chrono comparisons, and any public header using C++20 `<=>` or comparison-category traits.

## Risks
Risks center on constraint ordering, return-category strength, ADL behavior, and preserving standard comparison semantics for floating-point and user-defined types.

## Test/Build Signals
Build signals are C++20 constraint satisfaction and overload resolution. Tests should cover category conversions, fallback branch selection, floating-point edge cases where applicable, and transparent call objects.
