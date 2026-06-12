# Research: sources/llvm-project/libcxx/include/__compare/compare_partial_order_fallback.h

## Purpose
Provides the `compare_partial_order_fallback` customization-point object, preferring `partial_order` and otherwise synthesizing partial ordering from equality/less-than tests.

## Important APIs and Data Structures
- Primary declarations detected here: `__fn`, `_Tp`, `_Up`.
- Important callable surface includes `__go`, `partial_order`, `operator`.
- Configuration macros defined here include `_LIBCPP___COMPARE_COMPARE_PARTIAL_ORDER_FALLBACK`.
- The header is 76 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The control flow is primarily overload-ranking and constraint dispatch. CPOs try stronger/custom comparisons first, then fall back to synthesized equality/less-than branches, while category types compare against the standard zero operand.

## Dependencies
- Direct listed/unlisted header dependencies are `<__compare/ordering.h>`, `<__compare/partial_order.h>`, `<__concepts/boolean_testable.h>`, `<__config>`, `<__type_traits/decay.h>`, `<__type_traits/is_same.h>`, `<__utility/forward.h>`, `<__utility/priority_tag.h>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers feed concepts, algorithms, chrono comparisons, and any public header using C++20 `<=>` or comparison-category traits.

## Risks
Risks center on constraint ordering, return-category strength, ADL behavior, and preserving standard comparison semantics for floating-point and user-defined types.

## Test/Build Signals
Build signals are C++20 constraint satisfaction and overload resolution. Tests should cover category conversions, fallback branch selection, floating-point edge cases where applicable, and transparent call objects.
