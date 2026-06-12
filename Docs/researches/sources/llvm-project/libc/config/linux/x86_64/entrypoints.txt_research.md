# Research: sources/llvm-project/libc/config/linux/x86_64/entrypoints.txt

## Purpose
Defines the x86_64 Linux LLVM libc entrypoint surface.

## Important APIs/data structures
The file defines libc, libm, libmvec, and combined entrypoint lists. It includes broad C/POSIX/Linux coverage, including networking, dlfcn, fcntl, sched, stdio, syscalls, pthread, signal, spawn, search, threads, locale, wchar, nl_types, link, math/complex, `_Float16`, `_Float128`, bfloat16, stdfix, and conditional regex.

## Control flow
CMake groups entries by header area, conditionally appends feature-dependent math and experimental regex entries, and leaves known problematic entries commented.

## Dependencies
Depends on the largest Linux source-target surface in this subset, plus type support, syscall availability, experimental flags, and optional vector math infrastructure.

## Integration points
Acts as the primary full-featured Linux target configuration and is pruned by `x86_64/exclude.txt`.

## Risks
The surface is large enough for drift between headers, implementations, and platform availability. Comments note musl overlay incompatibilities and unavailable `epoll_pwait2` checks.

## Test/build signals
Full x86_64 LLVM libc builds, Linux syscall feature checks, math conformance tests, and experimental-entrypoint builds provide the best validation.
