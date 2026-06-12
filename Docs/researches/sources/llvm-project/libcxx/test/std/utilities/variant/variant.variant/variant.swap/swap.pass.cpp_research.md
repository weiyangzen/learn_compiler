# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant.swap/swap.pass.cpp

## Purpose
Exhaustively tests member and non-member `swap` for `std::variant`, including SFINAE, `noexcept`, same/different alternatives, valueless states, ADL swap, throwing moves, and libc++-specific exception guarantees.

## Important APIs/Data Structures
`variant::swap`, unqualified `swap`, `std::is_swappable_v`, `std::is_nothrow_swappable_v`, detection of member swap, `valueless_by_exception`, and instrumentation types such as `NothrowTypeImp`, `NonThrowingNonNoexceptType`, and `ThrowsOnSecondMove`.

## Control Flow
The test first defines swappability and throw-model types. Runtime helpers cover valueless swaps, same-alternative swaps, throwing same-alternative swaps, different-alternative swaps, throwing different-alternative swaps, SFINAE, and noexcept. `main` runs non-constexpr exception paths and constexpr-capable checks.

## Dependencies
Uses `<variant>`, `<type_traits>`, `<string>`, `<cstdlib>`, `<cassert>`, `test_convertible.h`, `test_macros.h`, and `variant_test_helpers.h`; sections are guarded by `TEST_HAS_NO_EXCEPTIONS` and `_LIBCPP_VERSION`.

## Integration Points
This is a high-value libc++ regression test because swap interacts with variant storage, active-index updates, ADL, exception safety, and public type traits.

## Risks
Some assertions are explicitly libc++-specific or implementation-strategy-sensitive, especially move counts and strong exception guarantee extensions.

## Test/Build Signals
C++17+ `.pass.cpp`; passing means SFINAE/noexcept traits, runtime state transitions, guarded exception checks, and C++20 constexpr checks all succeed.
