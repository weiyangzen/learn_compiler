# Research: sources/llvm-project/libcxx/include/__concepts/primary_template.h

## Purpose
Defines internal `__primary_template`, used to detect an uncustomized primary template specialization.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `__primary_template`.
- Configuration macros defined here include `_LIBCPP___TYPE_TRAITS_IS_PRIMARY_TEMPLATE_H`.
- The header is 34 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The header encodes compile-time boolean formulae through `concept` definitions and `requires` expressions. There is no runtime path; behavior is observed through overload participation and diagnostics.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config>`, `<__type_traits/is_same.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
It composes with neighboring concept headers and type traits, and is consumed broadly by ranges, comparison CPOs, chrono templates, and constrained library APIs.

## Risks
Small changes can alter overload resolution across the library. Main risks are asymmetric requirements, missing common-reference checks, accidental hard errors inside requires-expressions, and divergence from standard wording.

## Test/Build Signals
Build signals are C++20-only concept checks. Tests should be compile-time static assertions with positive/negative cases, proxy/reference-like types, arrays where relevant, and cvref variations.
