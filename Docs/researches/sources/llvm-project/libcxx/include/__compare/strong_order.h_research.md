# Research: sources/llvm-project/libcxx/include/__compare/strong_order.h

## Purpose
Provides the `strong_order` customization-point object, including integral, pointer-like, and floating-point bitwise total-order handling for strong ordering.

## Important APIs and Data Structures
- Primary declarations detected here: `__fn`, `_Tp`, `_Up`, `_Dp`, `_IntT`, `_IntType`.
- Important callable surface includes `NOLINTBEGIN`, `strong_ordering`, `NOLINTEND`, `constexpr`, `signbit`, `isnan`, `operator`.
- Configuration macros defined here include `_LIBCPP___COMPARE_STRONG_ORDER`.
- The header is 126 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The control flow is primarily overload-ranking and constraint dispatch. CPOs try stronger/custom comparisons first, then fall back to synthesized equality/less-than branches, while category types compare against the standard zero operand.

## Dependencies
- Direct listed/unlisted header dependencies are `<__bit/bit_cast.h>`, `<__compare/compare_three_way.h>`, `<__compare/ordering.h>`, `<__config>`, `<__math/traits.h>`, `<__type_traits/conditional.h>`, `<__type_traits/decay.h>`, `<__type_traits/is_floating_point.h>`, `<__type_traits/is_same.h>`, `<__utility/forward.h>`, `<__utility/priority_tag.h>`, `<cstdint>`, `<limits>`, `<__undef_macros>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers feed concepts, algorithms, chrono comparisons, and any public header using C++20 `<=>` or comparison-category traits.

## Risks
Risks center on constraint ordering, return-category strength, ADL behavior, and preserving standard comparison semantics for floating-point and user-defined types.

## Test/Build Signals
Build signals are C++20 constraint satisfaction and overload resolution. Tests should cover category conversions, fallback branch selection, floating-point edge cases where applicable, and transparent call objects.
