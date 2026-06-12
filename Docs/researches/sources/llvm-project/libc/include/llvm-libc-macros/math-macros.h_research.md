# Research: sources/llvm-project/libc/include/llvm-libc-macros/math-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/math-macros.h` provides portable macro definitions for floating-point classification, math error, and mathematical constant macros.

## Important APIs and Data Structures

Important macros exported or controlled here include `FP_NAN`, `FP_INFINITE`, `FP_ZERO`, `FP_SUBNORMAL`, `FP_NORMAL`, `FP_INT_UPWARD`, `FP_INT_DOWNWARD`, `FP_INT_TOWARDZERO`, `FP_INT_TONEARESTFROMZERO`, `FP_INT_TONEAREST`, `MATH_ERRNO`, `MATH_ERREXCEPT`, `HUGE_VAL`, `HUGE_VALF`, `INFINITY`, `NAN`, `FP_ILOGB0`, `FP_LLOGB0`, `FP_ILOGBNAN`, `FP_LLOGBNAN`, `__LIBC_SUPPORTS_MATH_ERRNO`, `__LIBC_SUPPORTS_MATH_ERREXCEPT`, `math_errhandling`, `M_E`, and 89 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are `limits-macros.h`. Conditional compilation keys visible in the file include `__FP_LOGBNAN_MIN`, `defined(__NVPTX__) || defined(__AMDGPU__) || defined(__SPIRV__) ||         \`, `defined(__FAST_MATH__) ||                                                  \`, `__LIBC_SUPPORTS_MATH_ERRNO && __LIBC_SUPPORTS_MATH_ERREXCEPT`, `__LIBC_SUPPORTS_MATH_ERRNO`, `__LIBC_SUPPORTS_MATH_ERREXCEPT`, `__FLT16_MANT_DIG__`, `__SIZEOF_FLOAT128__`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
