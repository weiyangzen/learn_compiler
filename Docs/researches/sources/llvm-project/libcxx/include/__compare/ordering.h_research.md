# Research: sources/llvm-project/libcxx/include/__compare/ordering.h

## Purpose
Implements the standard comparison category value types `partial_ordering`, `weak_ordering`, and `strong_ordering`, their constants, conversions, and zero comparisons.

## Important APIs and Data Structures
- Primary declarations detected here: `_OrdResult`, `_PartialOrdResult`, `partial_ordering`, `weak_ordering`, `strong_ordering`, `_CmpUnspecifiedParam`, `_Tp`, `__comparison_category`, `==`, `<`, `<=`, `>`, `>=`, `<=>`.
- Important callable surface includes `partial_ordering`, `less`, `equivalent`, `greater`, `unordered`, `weak_ordering`, `strong_ordering`, `equal`.
- Configuration macros defined here include `_LIBCPP___COMPARE_ORDERING_H`.
- The header is 283 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The control flow is primarily overload-ranking and constraint dispatch. CPOs try stronger/custom comparisons first, then fall back to synthesized equality/less-than branches, while category types compare against the standard zero operand.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config>`, `<__type_traits/enable_if.h>`, `<__type_traits/is_same.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`; `__has_attribute(__enable_if__)`.

## Integration Points
These headers feed concepts, algorithms, chrono comparisons, and any public header using C++20 `<=>` or comparison-category traits.

## Risks
The comparison category objects rely on exact signed-char sentinel values and constrained zero-comparison construction; changing the representation can break ABI or comparison semantics.

## Test/Build Signals
Build signals are C++20 constraint satisfaction and overload resolution. Tests should cover category conversions, fallback branch selection, floating-point edge cases where applicable, and transparent call objects.
