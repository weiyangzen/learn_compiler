# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_nolibc.cpp

## Purpose
This file provides no-libc fallback stubs for sanitizer-common functions that are normally implemented in libc-dependent runtime code. It keeps no-libc builds linkable without pulling in full platform services.

## Important APIs/Data Structures
The stubs include `LogMessageOnPrintf`, `InitTlsSize`, `WriteToSyslog`, `Abort`, `CreateDir`, `ListOfModules::init`, and `InitializePlatformCommonFlags`.

## Control Flow
There is almost no dynamic behavior. Most functions are explicit no-ops, `CreateDir` always reports failure, and `Abort` exits via `internal__exit(1)` instead of routing through libc.

## Dependencies
It depends on internal sanitizer headers for basic platform types and fallback libc shims, but deliberately avoids pulling in libc-dependent implementations.

## Integration Points
These definitions satisfy references from no-libc sanitizer builds when the full libc-dependent implementation file is not linked.

## Risks
The behavior is intentionally minimal, so callers must tolerate missing functionality. Logging disappears, directory creation never succeeds, module enumeration stays empty, and platform common flags are left untouched.

## Test/Build Signals
Conditional compilation is the main signal: the stubs are disabled on Windows, and some are further narrowed to Linux or non-Apple targets. Successful no-libc linkage is the actual outcome this file is designed to validate.
