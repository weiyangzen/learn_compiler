# Research: sources/llvm-project/libc/include/llvm-libc-macros/stdlib-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/stdlib-macros.h` provides portable macro definitions for stdlib exit and multibyte constants.

## Important APIs and Data Structures

Important macros exported or controlled here include `__need_NULL`, `EXIT_SUCCESS`, `EXIT_FAILURE`, `MB_CUR_MAX`, `RAND_MAX`.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are `stddef.h`. Conditional compilation keys visible in the file include `NULL`, `MB_CUR_MAX`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
