# Research: sources/linux/tools/include/linux/compiler.h

## Purpose
Central compiler abstraction for tools, defining barriers, attributes, compile-time assertions, branch prediction, type helpers, and `READ_ONCE`/`WRITE_ONCE`.

## Important APIs/data structures
`compiletime_assert`, `barrier`, `__always_inline`, `__maybe_unused`, `__used`, `__force`, `__iomem`, `likely`, `unlikely`, `READ_ONCE`, `WRITE_ONCE`, `__PASTE`, `OPTIMIZER_HIDE_VAR`, and build-bug support macros.

## Control flow
Compile-time assertions call an error-attributed extern when optimization can prove failure. `READ_ONCE` and `WRITE_ONCE` route fixed sizes through volatile aliasing types and larger objects through memcpy bracketed by compiler barriers.

## Dependencies
Includes `linux/compiler_types.h` and `linux/types.h`; uses compiler builtins and inline assembly.

## Integration points
Nearly every compatibility header depends on this file for annotations and safe single-access primitives.

## Risks
The memcpy path only provides compiler ordering, not CPU memory ordering. Some attributes are stubbed or weakened for userspace portability.

## Test/build signals
Compile with strict aliasing warnings, run smoke tests for `READ_ONCE`/`WRITE_ONCE` sizes, and verify build-bug diagnostics.
