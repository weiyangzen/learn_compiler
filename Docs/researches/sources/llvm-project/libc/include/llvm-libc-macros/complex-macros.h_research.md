# Research: sources/llvm-project/libc/include/llvm-libc-macros/complex-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/complex-macros.h` provides portable macro definitions for C complex type constructor and imaginary-unit macros.

## Important APIs and Data Structures

Important macros exported or controlled here include `__LLVM_LIBC_MACROS_COMPLEX_MACROS_H`, `__STDC_VERSION_COMPLEX_H__`, `complex`, `_Complex_I`, `I`, `__CMPLX`, `CMPLX`, `CMPLXF`, `CMPLXL`, `CMPLXF16`, `CMPLXF128`.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are `cfloat128-macros.h`, `cfloat16-macros.h`. Conditional compilation keys visible in the file include `__STDC_NO_COMPLEX__`, `__has_builtin(__builtin_complex)`, `LIBC_TYPES_HAS_CFLOAT16`, `!defined(__clang__) || (__clang_major__ >= 22 && __clang_minor__ > 0)`, `LIBC_TYPES_HAS_CFLOAT128`, `LIBC_TYPES_CFLOAT128_IS_COMPLEX_LONG_DOUBLE`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
