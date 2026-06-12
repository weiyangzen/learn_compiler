# Research: sources/linux/tools/testing/selftests/openat2/helpers.h

## Purpose
Defines the shared openat2 test contract, including the userspace `struct open_how` definition, syscall number fallback, resolve flag fallbacks, assertion macros, and helper prototypes.

## Important APIs/Data Structures
Important definitions include `struct open_how`, `OPEN_HOW_SIZE_VER0`, `OPEN_HOW_SIZE_LATEST`, `RESOLVE_*` constants, `ARRAY_LEN`, `BUILD_BUG_ON`, `E_func`, `E_assert`, and prototypes for openat2, renameat2, fd-link, and comparison helpers.

## Control Flow
The header itself has no runtime flow. Its macros wrap common setup calls so tests exit immediately through kselftest on failed prerequisites.

## Dependencies
Depends on Linux types, errno, kselftest helpers, syscall-number definitions from system headers when available, and the implementations in `helpers.c`.

## Integration Points
Included by `openat2_test.c`, `resolve_test.c`, `rename_attack_test.c`, and `helpers.c`, making it the ABI compatibility layer for kernels and libc headers that may not yet expose openat2 definitions.

## Risks
Fallback constants must match kernel UAPI. `E_*` macros turn setup failures into process-wide failures, so they are appropriate for prerequisites but not optional feature checks.

## Test/Build Signals
`BUILD_BUG_ON` users validate structure sizes at compile/runtime setup. Compilation across older libc headers confirms the fallback definitions are sufficient.
