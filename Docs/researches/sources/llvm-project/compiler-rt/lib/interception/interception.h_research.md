# Research: sources/llvm-project/compiler-rt/lib/interception/interception.h

## Purpose

`interception.h` is the core public/private macro interface for sanitizer function interception. It defines portable type aliases, wrapper naming, interceptor declarations, real-function storage, platform-specific interception dispatch, and dynamic-library lookup helpers.

## Important APIs and Data Structures

Important macros include `INTERCEPTOR`, `INTERCEPTOR_WITH_SUFFIX`, `DECLARE_REAL`, `DEFINE_REAL`, `DECLARE_REAL_AND_INTERCEPTOR`, `REAL`, `WRAP`, `TRAMPOLINE`, `INTERCEPT_FUNCTION`, and `INTERCEPT_FUNCTION_VER`. It also declares dynamic-loader helpers such as `OpenLibrary`, `LookupSymbol`, and `LookupSymbolNextVersioned`, plus `DoesNotSupportStaticLinking`.

## Control Flow

At preprocessing time, the header selects platform behavior. Apple uses `__DATA,__interpose` pairs. Windows exports `__asan_wrap_*` wrappers and delegates patching to Windows helpers. AIX uses visible aliases without weak symbols. ELF platforms use weak wrappers, optional assembly trampolines, and real-function pointers resolved through platform helpers. Fuchsia mostly preempts symbols directly.

## Dependencies

The header depends on sanitizer assembly/internal definitions, sanitizer platform macros, and platform-specific headers included at the end under `INCLUDED_FROM_INTERCEPTION_LIB`.

## Integration Points

Sanitizer runtimes include this header to define interceptors around libc, CRT, and OS APIs. The platform `.cpp` files implement the dynamic lookup and patching hooks declared here. Type tests validate the public typedef compatibility.

## Risks

Macro behavior is ABI- and linker-sensitive. Weak alias protocols must coexist with foreign interceptors. Apple interposition is compile-time, Windows patching is runtime, and Fuchsia has no generic interception. Static linking checks intentionally create link-time failures on unsupported ELF modes.

## Test/Build Signals

Signals include successful compilation on supported OSes only, working `INTERCEPT_FUNCTION` calls, correct `REAL(func)` calls, foreign-interceptor coexistence tests on Linux, and Windows interception unit tests using the same declarations.
