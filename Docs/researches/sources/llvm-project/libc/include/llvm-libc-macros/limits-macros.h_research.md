# Research: sources/llvm-project/libc/include/llvm-libc-macros/limits-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/limits-macros.h` provides portable macro definitions for C and POSIX integer, character, path, and pthread limit constants.

## Important APIs and Data Structures

Important macros exported or controlled here include `CHAR_BIT`, `MB_LEN_MAX`, `CHAR_WIDTH`, `SCHAR_WIDTH`, `UCHAR_WIDTH`, `SHRT_WIDTH`, `USHRT_WIDTH`, `INT_WIDTH`, `UINT_WIDTH`, `LONG_WIDTH`, `ULONG_WIDTH`, `LLONG_WIDTH`, `ULLONG_WIDTH`, `BOOL_WIDTH`, `SCHAR_MAX`, `UCHAR_MAX`, `__CHAR_UNSIGNED__`, `CHAR_MAX`, `SHRT_MAX`, `USHRT_MAX`, `INT_MAX`, `UINT_MAX`, `LONG_MAX`, `ULONG_MAX`, and 22 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are none declared. Conditional compilation keys visible in the file include `CHAR_BIT`, `__CHAR_BIT__`, `MB_LEN_MAX`, `CHAR_WIDTH`, `SCHAR_WIDTH`, `UCHAR_WIDTH`, `SHRT_WIDTH`, `__SHRT_WIDTH__`, `USHRT_WIDTH`, `INT_WIDTH`, `__INT_WIDTH__`, `UINT_WIDTH`, and 48 more.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
