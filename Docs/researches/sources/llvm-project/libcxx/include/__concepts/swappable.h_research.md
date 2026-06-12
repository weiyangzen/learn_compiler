# Research: sources/llvm-project/libcxx/include/__concepts/swappable.h

## Purpose
Implements C++20 swap customization-point internals and public `swappable`/`swappable_with` concepts.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `_Up`, `__fn`, `or`, `__unqualified_swappable_with`, `__swappable_arrays`, `__exchangeable`, `swappable`, `swappable_with`.
- Important callable surface includes `swap`, `_Tp`, `__swap`, `operator`, `exchange`.
- Configuration macros defined here include `_LIBCPP___CONCEPTS_SWAPPABLE_H`.
- The header is 123 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The header encodes compile-time boolean formulae through `concept` definitions and `requires` expressions. There is no runtime path; behavior is observed through overload participation and diagnostics.

## Dependencies
- Direct listed/unlisted header dependencies are `<__concepts/assignable.h>`, `<__concepts/class_or_enum.h>`, `<__concepts/common_reference_with.h>`, `<__concepts/constructible.h>`, `<__config>`, `<__cstddef/size_t.h>`, `<__type_traits/extent.h>`, `<__type_traits/is_nothrow_assignable.h>`, `<__type_traits/is_nothrow_constructible.h>`, `<__type_traits/remove_cvref.h>`, `<__utility/exchange.h>`, `<__utility/forward.h>`, `<__utility/move.h>`, `<__undef_macros>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
It composes with neighboring concept headers and type traits, and is consumed broadly by ranges, comparison CPOs, chrono templates, and constrained library APIs.

## Risks
The CPO must avoid recursive ADL traps, array/rvalue misuse, and incorrect noexcept propagation. Small constraint changes can affect overload resolution broadly.

## Test/Build Signals
Build signals are C++20-only concept checks. Tests should be compile-time static assertions with positive/negative cases, proxy/reference-like types, arrays where relevant, and cvref variations.
