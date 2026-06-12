# Research: sources/llvm-project/libc/include/llvm-libc-macros/endian-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/endian-macros.h` provides portable macro definitions for byte-order constants and host/network conversion macros.

## Important APIs and Data Structures

Important macros exported or controlled here include `LITTLE_ENDIAN`, `BIG_ENDIAN`, `BYTE_ORDER`, `htobe16`, `htobe32`, `htobe64`, `htole16`, `htole32`, `htole64`, `be16toh`, `be32toh`, `be64toh`, `le16toh`, `le32toh`, `le64toh`.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are `stdint-macros.h`. Conditional compilation keys visible in the file include `BYTE_ORDER == LITTLE_ENDIAN`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
