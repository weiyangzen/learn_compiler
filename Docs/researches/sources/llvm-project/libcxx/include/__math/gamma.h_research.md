# Research: sources/llvm-project/libcxx/include/__math/gamma.h

## Purpose

`gamma.h` provides internal libc++ wrappers for `lgamma`, `tgamma`, and a private reentrant `__lgamma_r` helper.

## Important APIs and Data Structures

- `lgamma(float/double/long double)` and integral `lgamma(_A1)` call `__builtin_lgamma*`.
- `tgamma(float/double/long double)` and integral `tgamma(_A1)` call `__builtin_tgamma*`.
- `__lgamma_r(double)` uses `lgamma_r` via an asm-named shim on POSIX-like targets, or falls back to `__builtin_lgamma` on MSVCRT-like targets.

## Control Flow

Most overloads are direct inline builtin calls. The POSIX `__lgamma_r` path creates a local `int __sign` and passes it to the shim, ignoring the sign output while avoiding redeclaration conflicts.

## Dependencies

The header depends on `enable_if`, `is_integral`, platform macros, object-format macros, and compiler support for asm labels and gamma builtins.

## Integration Points

It backs public `<cmath>` gamma overloads and internal code that needs reentrant log-gamma behavior without exposing platform-specific declarations.

## Risks

The asm alias must match the platform symbol name, including Mach-O underscore decoration. Windows lacks the reentrant function, so sign side effects differ from POSIX `lgamma_r`.

## Test and Build Signals

Signals include gamma overload tests, link tests for the `lgamma_r` shim on POSIX, Windows fallback builds, and special-value/domain behavior checks.
