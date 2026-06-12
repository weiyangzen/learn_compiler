# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/creation/no_rtti.cc

## Purpose
Exercises `shared_ptr` creation helpers and direct creation paths, usually covering allocation strategy, array support, feature macros, or regression fixes. The file also guards behavior when RTTI-dependent facilities are unavailable.

## Important APIs and Data Structures
Key APIs used: `std::allocate_shared<X>`. Local data structures and fixtures: `X`.

## Control Flow
Control flow is compile-time driven, with no substantial runtime harness beyond declarations and assertions. Success is measured at compile time through template instantiation, `static_assert`, or explicit declarations; there is no runtime result channel.

## Dependencies
Standard headers: `<memory>`. Testsuite helpers: `testsuite_allocator.h`.

## Integration Points
Integrates with libstdc++ `shared_ptr`/`weak_ptr` implementation details indirectly through the public API and regression-focused coverage for control-block behavior.

## Risks
Allocation-path tests can become stale if libstdc++ changes internal allocation strategy while preserving the external API contract.

## Test and Build Signals
DejaGNU directives: `// { dg-options "-fno-rtti" }`; `// { dg-do compile { target c++11 } }`; `// { dg-require-effective-target hosted }`. This is a compile-only conformance test; successful compilation is the signal unless `static_assert` or similar compile-time checks fail.
