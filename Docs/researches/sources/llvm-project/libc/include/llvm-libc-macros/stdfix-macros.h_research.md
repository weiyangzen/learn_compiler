# Research: sources/llvm-project/libc/include/llvm-libc-macros/stdfix-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/stdfix-macros.h` provides portable macro definitions for fixed-point support macros.

## Important APIs and Data Structures

Important macros exported or controlled here include `LIBC_COMPILER_HAS_FIXED_POINT`, `fract`, `accum`, `sat`, `SFRACT_FBIT`, `SFRACT_MIN`, `SFRACT_MAX`, `SFRACT_EPSILON`, `USFRACT_FBIT`, `USFRACT_MIN`, `USFRACT_MAX`, `USFRACT_EPSILON`, `FRACT_FBIT`, `FRACT_MIN`, `FRACT_MAX`, `FRACT_EPSILON`, `UFRACT_FBIT`, `UFRACT_MIN`, `UFRACT_MAX`, `UFRACT_EPSILON`, `LFRACT_FBIT`, `LFRACT_MIN`, `LFRACT_MAX`, `LFRACT_EPSILON`, and 37 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are none declared. Conditional compilation keys visible in the file include `__FRACT_FBIT__`, `LIBC_COMPILER_HAS_FIXED_POINT`, `__SFRACT_FBIT__`, `__SFRACT_MIN__`, `__SFRACT_MAX__`, `__SFRACT_EPSILON__`, `__USFRACT_FBIT__`, `__USFRACT_MAX__`, `__USFRACT_EPSILON__`, `__FRACT_MIN__`, `__FRACT_MAX__`, `__FRACT_EPSILON__`, and 37 more.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
