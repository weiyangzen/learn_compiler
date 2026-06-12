# Research: sources/llvm-project/libcxx/include/__concepts/relation.h

## Purpose
Defines `relation`, `equivalence_relation`, and `strict_weak_order` as predicate relationships over homogeneous and mixed operand pairs.

## Important APIs and Data Structures
- Primary declarations detected here: `_Rp`, `_Tp`, `_Up`, `relation`, `equivalence_relation`, `strict_weak_order`.
- Configuration macros defined here include `_LIBCPP___CONCEPTS_RELATION_H`.
- The header is 44 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The header encodes compile-time boolean formulae through `concept` definitions and `requires` expressions. There is no runtime path; behavior is observed through overload participation and diagnostics.

## Dependencies
- Direct listed/unlisted header dependencies are `<__concepts/predicate.h>`, `<__config>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
It composes with neighboring concept headers and type traits, and is consumed broadly by ranges, comparison CPOs, chrono templates, and constrained library APIs.

## Risks
Small changes can alter overload resolution across the library. Main risks are asymmetric requirements, missing common-reference checks, accidental hard errors inside requires-expressions, and divergence from standard wording.

## Test/Build Signals
Build signals are C++20-only concept checks. Tests should be compile-time static assertions with positive/negative cases, proxy/reference-like types, arrays where relevant, and cvref variations.
