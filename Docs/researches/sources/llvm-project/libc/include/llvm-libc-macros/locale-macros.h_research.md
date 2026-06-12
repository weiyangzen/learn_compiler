# Research: sources/llvm-project/libc/include/llvm-libc-macros/locale-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/locale-macros.h` provides portable macro definitions for locale category and mask constants.

## Important APIs and Data Structures

Important macros exported or controlled here include `LC_CTYPE`, `LC_NUMERIC`, `LC_TIME`, `LC_COLLATE`, `LC_MONETARY`, `LC_MESSAGES`, `LC_ALL`, `LC_GLOBAL_LOCALE`, `LC_CTYPE_MASK`, `LC_NUMERIC_MASK`, `LC_TIME_MASK`, `LC_COLLATE_MASK`, `LC_MONETARY_MASK`, `LC_MESSAGES_MASK`, `LC_ALL_MASK`.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are `../llvm-libc-types/locale_t.h`. Conditional compilation keys visible in the file include none declared.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
