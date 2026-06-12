# Research: sources/llvm-project/compiler-rt/lib/interception/interception_linux.cpp

## Purpose

`interception_linux.cpp` implements dynamic-library symbol lookup for non-Windows targets and the ELF-style interception setup used by Linux, BSD, Solaris, and Haiku. It resolves original functions behind sanitizer wrappers.

## Important APIs and Data Structures

It defines `DynamicLoaderAvailable`, `OpenLibrary`, `LookupSymbol`, `LookupSymbolDefault`, `LookupSymbolNext`, `LookupSymbolNextVersioned`, and overloads of `InterceptFunction`. Internal helper `GetFuncAddr` resolves real symbols while avoiding self-resolution to trampolines.

## Control Flow

Dynamic-loader helpers first verify weak `dlopen` and `dlsym` availability. Interception lookup tries `RTLD_NEXT`; if that fails, it tries `RTLD_DEFAULT` to find the real function even when the sanitizer library is later in search order. If the result is the trampoline itself, it is rejected. Versioned lookup uses `dlvsym` when available.

## Dependencies

The file depends on `interception.h`, `<dlfcn.h>`, weak dynamic-loader symbols, platform macros for glibc/BSD/NetBSD/Solaris/Haiku, and optional `dlvsym`.

## Integration Points

`interception_linux.h` expands `INTERCEPT_FUNCTION` into these calls. Linux interception tests validate direct, foreign, and trampoline-based coexistence.

## Risks

Loader ordering affects whether interception succeeds. Weak dynamic-loader symbols can be unavailable in restricted environments. NetBSD symbol renaming is hardcoded for `sigaction`. Versioned lookup depends on GNU-compatible `dlvsym`.

## Test/Build Signals

Signals include successful non-Windows compilation, non-null loader helpers in `DsoHelpers`, real `malloc`/ctype lookups, false results for missing symbols, and correct behavior when a foreign interceptor overrides sanitizer wrappers.
