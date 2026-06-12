# Research: sources/linux/tools/include/linux/build_bug.h

## Purpose
Supplies kernel-style compile-time assertion and build-bug macros for tools code.

## Important APIs/data structures
`BUILD_BUG_ON_ZERO`, `BUILD_BUG_ON_NOT_POWER_OF_2`, `BUILD_BUG_ON_INVALID`, `BUILD_BUG_ON_MSG`, `BUILD_BUG_ON`, `BUILD_BUG`, `static_assert`, and `ASSERT_STRUCT_OFFSET`.

## Control flow
Macros route conditions through compiler assertions, static assertions, or unevaluated `sizeof` expressions so invalid code fails during compilation without runtime code generation.

## Dependencies
Includes `linux/compiler.h` for `compiletime_assert` and `__force`; uses `offsetof` for offset checks.

## Integration points
Used by bitfield, bits, array, and structure layout helpers to enforce invariants in shared headers.

## Risks
Some checks require compiler optimization or integer constant expressions to fire. Diagnostics depend on compiler support for error attributes and `_Static_assert`.

## Test/build signals
Negative compile tests are the main signal, especially power-of-two checks and structure offset assertions.
