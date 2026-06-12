# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_nolibc.cpp

## Purpose
This file supplies no-libc or weak stub implementations for common sanitizer APIs so no-libc-dependent sources can link in restricted runtime configurations.

## Important APIs/data structures
Stubbed functions include `LogMessageOnPrintf`, `InitTlsSize`, `WriteToSyslog`, `Abort`, `CreateDir`, `ListOfModules::init`, and `InitializePlatformCommonFlags`.

## Control flow
There is minimal control flow. Most functions are no-ops or return failure. `Abort` exits through `internal__exit(1)` on non-Windows platforms.

## Dependencies
It includes `sanitizer_common.h`, `sanitizer_flags.h`, `sanitizer_libc.h`, and `sanitizer_platform.h`. Platform guards exclude Windows and Apple where other implementations exist.

## Integration points
The file links into sanitizer configurations that intentionally avoid libc-dependent helpers but still reference common APIs from shared no-libc code.

## Risks
These stubs intentionally disable behavior such as syslog writing, module enumeration, directory creation, and platform flag initialization. Accidentally linking this file where full libc-dependent behavior is required would silently reduce functionality.

## Test/build signals
Signals are no-libc sanitizer builds and link tests. Runtime expectations should assert graceful no-op behavior rather than full logging, module discovery, or directory creation.
