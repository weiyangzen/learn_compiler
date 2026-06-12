# Research: sources/llvm-project/compiler-rt/lib/interception/interception_linux.h

## Purpose

`interception_linux.h` declares ELF-platform interception helpers and defines macros that map generic interceptor setup to Linux/BSD/Solaris/Haiku lookup functions.

## Important APIs and Data Structures

The header declares two `InterceptFunction` overloads: one for unversioned symbols and one for versioned symbols. It defines `INTERCEPT_FUNCTION_LINUX_OR_FREEBSD(func)` and `INTERCEPT_FUNCTION_VER_LINUX_OR_FREEBSD(func, symver)`.

## Control Flow

The file can only be included from the interception library. Macro expansion casts `func` through `decltype(REAL(func))` before converting to `uptr`, which disambiguates overloaded fortified libc functions. Versioned interception uses the versioned overload on glibc, FreeBSD, or NetBSD and otherwise falls back to unversioned interception.

## Dependencies

It depends on platform macros, `INCLUDED_FROM_INTERCEPTION_LIB`, `REAL`, `TRAMPOLINE`, and `uptr` definitions from `interception.h`.

## Integration Points

`interception.h` includes this file for Linux, FreeBSD, NetBSD, Solaris, and Haiku and exposes the macros as `INTERCEPT_FUNCTION` and `INTERCEPT_FUNCTION_VER`.

## Risks

The casts are necessary for `_FORTIFY_SOURCE` overloads; removing them can select the wrong function type. Versioned behavior differs across ELF platforms, so tests must cover both versioned and fallback paths where possible.

## Test/Build Signals

Signals include successful builds on supported ELF platforms, correct macro expansion for overloaded functions, and Linux unit tests proving `INTERCEPT_FUNCTION` populates `REAL(func)` while detecting overridden wrappers.
