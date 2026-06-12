# Research: sources/llvm-project/compiler-rt/lib/interception/interception_aix.h

## Purpose

`interception_aix.h` declares the AIX-specific interception helper and maps the generic `INTERCEPT_FUNCTION` macro to AIX runtime lookup.

## Important APIs and Data Structures

The header declares `__interception::InterceptFunction(const char *name, uptr *ptr_to_real, uptr func, uptr wrapper)`. It defines `INTERCEPT_FUNCTION_AIX(func)`, which passes the public function address, wrapper address, and storage for `REAL(func)`.

## Control Flow

The header is included only through `interception.h` with `INCLUDED_FROM_INTERCEPTION_LIB` set. Macro expansion routes interceptor setup to the AIX implementation and uses `WRAP(func)` rather than weak alias trampolines.

## Dependencies

It depends on `SANITIZER_AIX`, interceptor macro definitions from `interception.h`, and sanitizer `uptr` typing in the `__interception` namespace.

## Integration Points

On AIX, `interception.h` includes this file and defines `INTERCEPT_FUNCTION` and `INTERCEPT_FUNCTION_VER` in terms of `INTERCEPT_FUNCTION_AIX`. Sanitizer runtime source files use the generic macro and remain mostly platform-neutral.

## Risks

The include guard and `INCLUDED_FROM_INTERCEPTION_LIB` check prevent accidental standalone use. Address casts and wrapper naming must stay aligned with AIX alias rules in `interception.h`.

## Test/Build Signals

Signals include successful AIX compiler-rt builds, correct macro expansion for interceptors, and real-function pointers populated through `interception_aix.cpp`.
