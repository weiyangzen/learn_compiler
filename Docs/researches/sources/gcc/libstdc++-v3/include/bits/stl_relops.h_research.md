# Research: sources/gcc/libstdc++-v3/include/bits/stl_relops.h

## Purpose

This header implements `std::rel_ops`, the legacy namespace that synthesizes `!=`, `>`, `<=`, and `>=` from `==` and `<`. Its job is narrow: satisfy the standard requirement that `<utility>` provide `rel_ops`, while steering users toward modern comparison facilities.

## Important APIs and data structures

- Namespace `std::rel_ops`, marked `_GLIBCXX20_DEPRECATED_SUGGEST("<=>")`.
- Four unconstrained function templates:
  - `operator!=` defined as `!(__x == __y)`,
  - `operator>` defined as `__y < __x`,
  - `operator<=` defined as `!(__y < __x)`,
  - `operator>=` defined as `!(__x < __y)`.

There are no stateful data structures in this file.

## Control flow

- Each operator is a one-step wrapper around `==` or `<`.
- No dispatch logic, traits, or overload constraints exist here.
- Because the templates are unconstrained, overload resolution happens entirely outside this header based on whether `==` or `<` are otherwise valid.

## Dependencies

- This file is intentionally minimal and depends only on the surrounding library namespace/version macros.
- It is included by `<utility>`, not meant for direct standalone use.
- The deprecation path relies on C++20-era comparison direction favoring `<=>`.

## Integration points

- User code can opt into `std::rel_ops` and obtain missing relational operators for custom types that define only `==` and `<`.
- Libstdc++ explicitly documents that its own headers must not depend on `rel_ops`, because the templates are overly greedy and can create ambiguities.

## Risks

- Unconstrained templates are the main hazard: they can hijack overload resolution and create ambiguous or surprising calls.
- Because the operators live in a namespace users may import wholesale, regressions here can affect broad legacy code patterns.
- This header is effectively frozen compatibility support; changing semantics would risk user breakage disproportionate to its size.

## Test/build signals

- The namespace deprecation annotation is the primary modern build signal.
- The file comments explicitly frame `<=>` as the preferred replacement, which implies tests should verify deprecation behavior in C++20+ modes.
- Useful coverage is small but important: confirm each generated operator delegates correctly and that no additional constraints or hidden behavior exist.
