# Research: sources/llvm-project/libcxx/include/__concepts/common_reference_with.h

## Purpose
Defines `common_reference_with`, requiring a symmetric common reference type and convertibility from both operands.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `_Up`, `common_reference_with`.
- Configuration macros defined here include `_LIBCPP___CONCEPTS_COMMON_REFERENCE_WITH_H`.
- The header is 37 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The header encodes compile-time boolean formulae through `concept` definitions and `requires` expressions. There is no runtime path; behavior is observed through overload participation and diagnostics.

## Dependencies
- Direct listed/unlisted header dependencies are `<__concepts/convertible_to.h>`, `<__concepts/same_as.h>`, `<__config>`, `<__type_traits/common_reference.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
It composes with neighboring concept headers and type traits, and is consumed broadly by ranges, comparison CPOs, chrono templates, and constrained library APIs.

## Risks
Small changes can alter overload resolution across the library. Main risks are asymmetric requirements, missing common-reference checks, accidental hard errors inside requires-expressions, and divergence from standard wording.

## Test/Build Signals
Build signals are C++20-only concept checks. Tests should be compile-time static assertions with positive/negative cases, proxy/reference-like types, arrays where relevant, and cvref variations.
