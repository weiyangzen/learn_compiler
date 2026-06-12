# Research: sources/linux/tools/testing/selftests/futex/include/futex2test.h

## Purpose
Adds futex2 syscall constants, structs, and wrappers for futex tests.

## Important APIs/Data Structures
Defines fallback syscall numbers for `futex_waitv`, `futex_wake`, and `futex_wait`; flags such as `FUTEX2_SIZE_U32`, `FUTEX2_NUMA`, `FUTEX2_MPOL`; `struct futex32_numa`; and wrappers `futex_waitv`, `futex2_wait`, `futex2_wake`.

## Control Flow
Wrappers directly call `syscall()` with converted timeout structures where needed.

## Dependencies
Requires Linux time types, futex base definitions from includers, and syscall availability in the running kernel.

## Integration Points
Shared by futex waitv and NUMA/MPOL tests to exercise newer futex interfaces while tolerating older user headers.

## Risks
Hard-coded syscall numbers may not match every architecture. `futex_waitv()` assumes non-null timeout and dereferences it.

## Test/Build Signals
Compile success validates headers; runtime unsupported syscalls manifest as errno failures in consuming tests.
