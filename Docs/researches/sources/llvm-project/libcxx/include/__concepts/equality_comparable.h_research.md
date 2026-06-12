# Research: sources/llvm-project/libcxx/include/__concepts/equality_comparable.h

## Purpose
Defines weak equality comparability plus public `equality_comparable` and `equality_comparable_with` concepts.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `_Up`, `__weakly_equality_comparable_with`, `equality_comparable`, `equality_comparable_with`.
- Important callable surface includes `defined`.
- Configuration macros defined here include `_LIBCPP___CONCEPTS_EQUALITY_COMPARABLE_H`.
- The header is 58 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The header encodes compile-time boolean formulae through `concept` definitions and `requires` expressions. There is no runtime path; behavior is observed through overload participation and diagnostics.

## Dependencies
- Direct listed/unlisted header dependencies are `<__concepts/boolean_testable.h>`, `<__concepts/common_reference_with.h>`, `<__concepts/comparison_common_type.h>`, `<__config>`, `<__type_traits/common_reference.h>`, `<__type_traits/make_const_lvalue_ref.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
It composes with neighboring concept headers and type traits, and is consumed broadly by ranges, comparison CPOs, chrono templates, and constrained library APIs.

## Risks
Small changes can alter overload resolution across the library. Main risks are asymmetric requirements, missing common-reference checks, accidental hard errors inside requires-expressions, and divergence from standard wording.

## Test/Build Signals
Build signals are C++20-only concept checks. Tests should be compile-time static assertions with positive/negative cases, proxy/reference-like types, arrays where relevant, and cvref variations.
