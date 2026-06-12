# Research: sources/llvm-project/libcxx/test/support/test.workarounds/c1xx_broken_is_trivially_copyable.pass.cpp

## Purpose
Verifies the `TEST_WORKAROUND_MSVC_BROKEN_IS_TRIVIALLY_COPYABLE` macro reflects known MSVC frontend behavior.

## Important APIs/Data Structures
Defines struct `S` with defaulted copy/move constructors and deleted copy/move assignment, then checks `std::is_trivially_copyable<S>`.

## Control Flow
`main` selects the expected `static_assert` based on whether the workaround macro is defined.

## Dependencies
Includes `<type_traits>`, `test_macros.h`, and `test_workarounds.h`. Unsupported in C++03.

## Integration Points
Ensures test-suite workaround macros match the active compiler behavior before other tests rely on them.

## Risks
Compiler fixes or regressions require updating `test_workarounds.h`; otherwise this test will fail and signal stale configuration.

## Test/Build Signals
Compilation success confirms the workaround macro agrees with observed type-trait behavior.
