# Research: sources/gcc/libsanitizer/interception/interception_linux.h

## Purpose
This header declares the Linux-like interception backend API and packages it into convenience macros used by sanitizer runtimes.

## Important APIs/data structures
- `__interception::InterceptFunction(...)` is declared in two overloads: one plain-name form and one symbol-version form.
- `INTERCEPT_FUNCTION_LINUX_OR_FREEBSD(func)` computes the correct typed addresses for `REAL(func)`, the public symbol, and the trampoline.
- `INTERCEPT_FUNCTION_VER_LINUX_OR_FREEBSD(func, symver)` routes through the versioned overload when `dlvsym` is available.
- The header enforces inclusion from `interception.h` via `INCLUDED_FROM_INTERCEPTION_LIB`.

## Control flow
This file provides compile-time macro expansion only. Runtime flow occurs when the macros invoke the corresponding backend implementation in `interception_linux.cpp`.

## Dependencies
It depends on platform macros indicating a Linux-like target, on `interception.h` for `REAL`, `TRAMPOLINE`, and `uptr`, and on the presence of `dlvsym` only for specific libc/platform combinations.

## Integration points
It is the Linux-family integration layer between generic interceptor definitions in sanitizer runtimes and the actual symbol-resolution backend.

## Risks
The typed cast inside `INTERCEPT_FUNCTION_LINUX_OR_FREEBSD` is deliberately subtle: it disambiguates overloaded fortified glibc functions. Any change that drops that `decltype(REAL(func))` cast could reintroduce hard-to-debug overload or type-mismatch failures.

## Test/build signals
The header’s guard against direct inclusion is a useful build signal because it protects macro assumptions. The listed subset pairs it directly with `interception_linux.cpp`, which provides a clean declaration/implementation split.
