# Research: sources/llvm-project/libcxx/include/__compare/common_comparison_category.h

## Purpose
Computes the strongest comparison category common to a pack of comparison category types.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `common_comparison_category`, `_CCC`, `common_comparison_category_t`.
- Important callable surface includes `__type_to_enum`, `__compute_comp_type`, `__get_comp_type`, `constexpr`, `decltype`.
- Configuration macros defined here include `_LIBCPP___COMPARE_COMMON_COMPARISON_CATEGORY_H`.
- The header is 87 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The control flow is primarily overload-ranking and constraint dispatch. CPOs try stronger/custom comparisons first, then fall back to synthesized equality/less-than branches, while category types compare against the standard zero operand.

## Dependencies
- Direct listed/unlisted header dependencies are `<__compare/ordering.h>`, `<__config>`, `<__cstddef/size_t.h>`, `<__type_traits/is_same.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers feed concepts, algorithms, chrono comparisons, and any public header using C++20 `<=>` or comparison-category traits.

## Risks
Risks center on constraint ordering, return-category strength, ADL behavior, and preserving standard comparison semantics for floating-point and user-defined types.

## Test/Build Signals
Build signals are C++20 constraint satisfaction and overload resolution. Tests should cover category conversions, fallback branch selection, floating-point edge cases where applicable, and transparent call objects.
