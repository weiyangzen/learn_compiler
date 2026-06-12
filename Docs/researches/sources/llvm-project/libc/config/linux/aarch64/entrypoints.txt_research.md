# Research: sources/llvm-project/libc/config/linux/aarch64/entrypoints.txt

## Purpose
Provides the AArch64 Linux LLVM libc entrypoint inventory for libc, libm, optional vector math, and the combined target surface.

## Important APIs/data structures
The file defines `TARGET_LIBC_ENTRYPOINTS`, `TARGET_LIBM_ENTRYPOINTS`, `TARGET_LIBMVEC_ENTRYPOINTS`, and `TARGET_LLVMLIBC_ENTRYPOINTS`. It covers POSIX/Linux areas including dlfcn, fcntl, poll, sched, stdio, syscalls, sockets, termios, unistd, wchar/wctype, pthread, signal, spawn, search, threads, and a broad math/complex set including `_Float16`, `_Float128`, and bfloat16 families.

## Control flow
CMake accumulates large grouped lists and includes conditional additions for experimental regex and feature-dependent floating types. Commented sections document intentionally disabled or delayed entries.

## Dependencies
The inventory depends on many LLVM libc source targets plus platform syscall availability, floating-type support, and full-build/experimental configuration flags.

## Integration points
This is the central symbol selection file for AArch64 Linux libc builds. It integrates with architecture headers, `exclude.txt`, generated entrypoint aggregation, and platform-specific syscall implementations.

## Risks
Large platform surfaces are prone to drift: syscall availability, musl overlay compatibility, long double behavior, and older clang `_Float16` issues are explicitly called out. Duplicate or misnamed labels can break configure or link steps.

## Test/build signals
A full AArch64 Linux libc build, target-specific unit tests, syscall availability checks, and experimental-entrypoint builds provide the strongest signals.
