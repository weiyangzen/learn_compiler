# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/limits/numeric.limits.members/has_denorm.pass.cpp

## purpose
- Validates `numeric_limits<T>::has_denorm` classifications across the standard arithmetic type matrix and guarded libc++ extension types.

## important APIs/data structures
- Core template: `std::numeric_limits<T>`.
- Member/API under test: `numeric_limits<T>::has_denorm` classifications.
- Common type matrix includes bool, character types, signed and unsigned integer widths, floating types, and guarded extension types such as `char8_t`, `__int128_t`, or `_BitInt` where present.

## control flow
- `main` executes the conformance scenario with 4 `static_assert` checks, 0 runtime assertions, 0 throw sites, and 0 catch handlers.
- The path returns zero only after all assertions and expected exception transitions succeed.

## dependencies
- Direct dependencies are `<limits>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`.

## integration points
- Integrates with the libc++ `support.limits` numeric_limits member matrix.
- Platform/compiler extension guards connect the test to target ABI and arithmetic representation support.

## risks
- Expected values depend on platform ABI, floating-point format, compiler extensions, and target math behavior.
- Optional types and `_BitInt` coverage require correct test-harness guards to avoid false failures on unsupported targets.

## test/build signals
- Expected signal is compile/run success with 4 `static_assert` checks and 0 runtime assertions.
- Build matrix constraints: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`.
