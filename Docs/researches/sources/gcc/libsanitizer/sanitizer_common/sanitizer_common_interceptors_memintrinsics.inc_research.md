# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_memintrinsics.inc

## Purpose
This include provides common interceptors for memory intrinsic functions such as `memset`, `memmove`, `memcpy`, ARM EABI memory routines, and `bzero`. It lets each sanitizer runtime reuse the same range-marking logic while still supplying tool-specific entry/exit macros.

## Important APIs/Data Structures
The main surface is a set of overridable macros: `COMMON_INTERCEPTOR_MEMSET_IMPL`, `COMMON_INTERCEPTOR_MEMMOVE_IMPL`, and `COMMON_INTERCEPTOR_MEMCPY_IMPL`. The file then defines concrete `INTERCEPTOR` bodies for `memset`, `memmove`, `memcpy`, `__aeabi_*`, `__bzero`, and `bzero`, plus the public initializer `InitializeMemintrinsicInterceptors()`.

## Control Flow
Every interceptor first checks whether the runtime is initialized. If not, it falls back to internal implementations to avoid re-entering partially initialized state. Once live, it enters the tool-specific interceptor context, consults `common_flags()->intercept_intrin`, marks read and/or write ranges, and dispatches to the real implementation. `INIT_MEMCPY` has a special path on platforms where `memcpy` and `memmove` are the same symbol.

## Dependencies
This file requires `interception/interception.h`, `sanitizer_platform_interceptors.h`, common sanitizer flags, and a host translation unit that defines the interceptor control macros listed in the file header. It also depends on `REAL(...)`, `ASSIGN_REAL(...)`, and `COMMON_INTERCEPT_FUNCTION(...)` from the interception layer.

## Integration Points
Tool-specific interceptor source files include this file after providing the required macros. `InitializeMemintrinsicInterceptors` is then called from the runtime's broader interceptor initialization path to bind the selected symbols.

## Risks
Correctness depends on the including file honoring the macro contract. Platform aliasing is another risk: the file explicitly switches `memcpy` over to `memmove` semantics on Apple, Windows 64-bit, and AIX because those environments can alias the routines. Missing one of those platform quirks would make the interceptor self-corrupting.

## Test/Build Signals
Most code is conditionally compiled behind `SANITIZER_INTERCEPT_*` feature macros, so symbol coverage is a build-time signal. The top-level `#error` around `SANITIZER_REDEFINE_BUILTINS_H` also enforces the intended include discipline.
