# Research: sources/llvm-project/libcxx/include/__compare/synth_three_way.h

## Purpose
Defines internal `__synth_three_way` and its result alias for algorithms that need a three-way comparison synthesized from `<=>` or `<`.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `_Up`.
- Important callable surface includes `constexpr`, `decltype`.
- Configuration macros defined here include `_LIBCPP___COMPARE_SYNTH_THREE_WAY_H`.
- The header is 54 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The control flow is primarily overload-ranking and constraint dispatch. CPOs try stronger/custom comparisons first, then fall back to synthesized equality/less-than branches, while category types compare against the standard zero operand.

## Dependencies
- Direct listed/unlisted header dependencies are `<__compare/ordering.h>`, `<__compare/three_way_comparable.h>`, `<__concepts/boolean_testable.h>`, `<__config>`, `<__utility/declval.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers feed concepts, algorithms, chrono comparisons, and any public header using C++20 `<=>` or comparison-category traits.

## Risks
Risks center on constraint ordering, return-category strength, ADL behavior, and preserving standard comparison semantics for floating-point and user-defined types.

## Test/Build Signals
Build signals are C++20 constraint satisfaction and overload resolution. Tests should cover category conversions, fallback branch selection, floating-point edge cases where applicable, and transparent call objects.
