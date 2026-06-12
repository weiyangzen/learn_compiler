# Research: sources/llvm-project/libcxx/test/support/compare_types.h

## Purpose
Catalogs comparison probe types for C++20 comparison concepts and synthesized comparison operators. The file intentionally defines complete, partial, deleted, asymmetric, and unusual-return comparison surfaces.

## Important APIs/data structures
Types include defaulted equality and three-way forms (`cxx20_member_eq`, `friend_three_way_comparable`), explicitly declared relational operators, missing or deleted operator variants (`no_eq`, `no_lt`, deleted `!=` forms), wrong-return-type probes, explicit-bool return probes, cross-type totally-ordered probes, ordering-category probes, forwarding-sensitive `ForwardingTestObject`, and non-copyable equality-with-int types.

## Control flow
There is little runtime flow; most entities are declarations for overload resolution and concepts. `ForwardingTestObject` returns different booleans for rvalue and const-lvalue operator overloads so forwarding behavior is observable.

## Dependencies
Uses `<compare>`, `<concepts>`, and `<type_traits>`.

## Integration points
Included by tests for `std::equality_comparable`, `std::totally_ordered`, ranges comparison utilities, rewritten candidates, and forwarding behavior in comparison wrappers.

## Risks
Many functions are declared but intentionally not defined. They are safe for unevaluated concept checks but will link-fail if tests try to call most of them at runtime. Some types depend on nuanced overload resolution, so small declaration changes can invalidate many concept tests.

## Test/build signals
Expected failures appear as static assertion or concept satisfaction changes. Runtime use should be limited to types with defined constexpr bodies, such as `ForwardingTestObject`.
