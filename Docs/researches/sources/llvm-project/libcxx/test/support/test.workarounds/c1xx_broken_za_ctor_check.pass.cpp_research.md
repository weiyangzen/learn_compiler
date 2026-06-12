# Research: sources/llvm-project/libcxx/test/support/test.workarounds/c1xx_broken_za_ctor_check.pass.cpp

## Purpose
Verifies the `TEST_WORKAROUND_MSVC_BROKEN_ZA_CTOR_CHECK` macro for a known MSVC constructor-access/SFINAE issue.

## Important APIs/Data Structures
Defines move-only-like `X` with private copy operations, `PushFront(X&&)`, and overload set `test` that probes `PushFront(std::declval<T>())`.

## Control Flow
`main` selects the expected `static_assert` depending on the workaround macro.

## Dependencies
Includes `<type_traits>`, `<utility>`, `test_macros.h`, and `test_workarounds.h`. Unsupported in C++03.

## Integration Points
Guards workaround usage in container tests that depend on correct constructor and access checking in unevaluated contexts.

## Risks
A compiler behavior change requires synchronizing the workaround macro. The probe is intentionally narrow to the historical issue.

## Test/Build Signals
Compilation success means the macro matches the compiler’s SFINAE behavior.
