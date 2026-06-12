# Research: sources/llvm-project/libc/include/llvm-libc-macros/float-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/float-macros.h` provides portable macro definitions for floating-point radix, precision, exponent, and decimal constants.

## Important APIs and Data Structures

Important macros exported or controlled here include `FLT_RADIX`, `FLT_EVAL_METHOD`, `FLT_ROUNDS`, `FLT_DECIMAL_DIG`, `DBL_DECIMAL_DIG`, `LDBL_DECIMAL_DIG`, `DECIMAL_DIG`, `FLT_DIG`, `DBL_DIG`, `LDBL_DIG`, `FLT_MANT_DIG`, `DBL_MANT_DIG`, `LDBL_MANT_DIG`, `FLT_MIN`, `DBL_MIN`, `LDBL_MIN`, `FLT_MAX`, `DBL_MAX`, `LDBL_MAX`, `FLT_TRUE_MIN`, `DBL_TRUE_MIN`, `LDBL_TRUE_MIN`, `FLT_EPSILON`, `DBL_EPSILON`, and 16 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are none declared. Conditional compilation keys visible in the file include `FLT_RADIX`, `FLT_EVAL_METHOD`, `FLT_ROUNDS`, `__has_builtin(__builtin_flt_rounds)`, `FLT_DECIMAL_DIG`, `DBL_DECIMAL_DIG`, `LDBL_DECIMAL_DIG`, `DECIMAL_DIG`, `FLT_DIG`, `DBL_DIG`, `LDBL_DIG`, `FLT_MANT_DIG`, and 29 more.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
