# Research: sources/llvm-project/libcxx/include/__compare/is_eq.h

## Purpose
Defines small C++20 predicates such as `is_eq`, `is_neq`, `is_lt`, `is_lteq`, `is_gt`, and `is_gteq` for interpreting comparison category results against zero.

## Important APIs and Data Structures
- Important callable surface includes `defined`, `is_neq`, `is_lt`, `is_lteq`, `is_gt`, `is_gteq`.
- Configuration macros defined here include `_LIBCPP___COMPARE_IS_EQ_H`.
- The header is 35 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The control flow is primarily overload-ranking and constraint dispatch. CPOs try stronger/custom comparisons first, then fall back to synthesized equality/less-than branches, while category types compare against the standard zero operand.

## Dependencies
- Direct listed/unlisted header dependencies are `<__compare/ordering.h>`, `<__config>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers feed concepts, algorithms, chrono comparisons, and any public header using C++20 `<=>` or comparison-category traits.

## Risks
Risks center on constraint ordering, return-category strength, ADL behavior, and preserving standard comparison semantics for floating-point and user-defined types.

## Test/Build Signals
Build signals are C++20 constraint satisfaction and overload resolution. Tests should cover category conversions, fallback branch selection, floating-point edge cases where applicable, and transparent call objects.
