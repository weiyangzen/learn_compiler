# Research: sources/llvm-project/libc/src/__support/macros/null_check.h

## Purpose
Defines optional trap-based null and sentinel-value checks for hardened libc builds.

## Important APIs/Data Structures
- `LIBC_CRASH_ON_NULLPTR(ptr)` traps when `ptr == nullptr` if `LIBC_ADD_NULL_CHECKS` is enabled.
- `LIBC_CRASH_ON_VALUE(var, value)` traps when two values compare equal if null checks are enabled.

## Control Flow
- When `LIBC_ADD_NULL_CHECKS` is not defined, both macros compile to empty do-while blocks.
- Enabled checks use `LIBC_UNLIKELY` and `__builtin_trap`.

## Dependencies
- Depends on config and optimization macros.
- Relies on compiler/built-in trap support or config-provided shims.

## Integration Points
- Used in fixed-point division and other low-level routines to optionally fail fast on undefined inputs.
- Provides a compile-time hardening knob without changing call-site syntax.

## Risks
- Disabled mode intentionally does not protect against null/value undefined behavior.
- Enabled traps are abrupt and may not produce diagnostic context.

## Test/Build Signals
- Build tests should inspect both enabled and disabled macro expansion paths.
- Runtime hardened tests can verify trap behavior for null and zero-divisor cases.
