# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.void/swap/free.swap.pass.cpp

## Purpose
This test covers the free `swap(expected<void, E>&, expected<void, E>&)` overload. It validates constraints, `noexcept` propagation, state transitions between valued and unexpected objects, ADL swap use for errors, tail-padding safety, and exception safety.

## Important APIs/Data Structures
The file uses `std::expected<void, E>`, unqualified `swap`, `std::is_swappable_v`, and a `FreeSwapNoexcept` concept. Local negative types model non-swappable, non-move-constructible, throwing-move, and throwing-swap error types. Shared helper types from `../../types.h` include `ADLSwap`, `Traced`, `ThrowOnMove`, and `TailClobbererNonTrivialMove`.

## Control Flow
Compile-time checks first prove the overload participates only when `E` is swappable and move-constructible, and that its exception specification follows nothrow move construction plus nothrow swap. `test()` swaps all four state combinations and checks resulting `has_value()` and error contents. `testException()` triggers throwing moves and verifies the original states remain intact.

## Dependencies
The test includes `<expected>`, `<type_traits>`, `<utility>`, `<cassert>`, `../../types.h`, and `test_macros.h`. It is C++23-only through the `UNSUPPORTED` annotations.

## Integration Points
It shares helper error types with the broader `expected` test suite and validates the free swap overload by relying on ADL. The tail-clobberer cases connect to libc++ layout optimizations where the discriminator can be placed in tail padding.

## Risks
The highest-risk area is ordering of discriminator writes relative to error object construction and destruction. Implementations that update the `has_value` flag too early, bypass ADL swap, or weaken constraints can pass simple swaps but fail these state and padding cases.

## Test/Build Signals
Passing signals are all static assertions, runtime state assertions, `static_assert(test())`, and exception-safety assertions under exception-enabled builds. The file is skipped for C++20 and older modes.
