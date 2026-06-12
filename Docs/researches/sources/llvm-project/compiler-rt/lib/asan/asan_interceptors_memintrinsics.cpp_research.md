# Research: sources/llvm-project/compiler-rt/lib/asan/asan_interceptors_memintrinsics.cpp

## Purpose
This file implements ASan-checked versions of `memcpy`, `memmove`, and `memset`, plus exported `__asan_mem*` entry points used by compiler instrumentation.

## Important APIs/Data Structures
Important macros are `ASAN_MEMCPY_IMPL`, `ASAN_MEMSET_IMPL`, and `ASAN_MEMMOVE_IMPL`. Public functions are `__asan_memcpy`, `__asan_memset`, and `__asan_memmove`. On Fuchsia, libc symbols are aliases to these functions.

## Control Flow
If `replace_intrin_cached` is enabled, the implementation validates read and write ranges and checks `memcpy` overlap unless source and destination are identical. If ASan is not initialized and replacement is disabled, it falls back to internal memory routines. Otherwise it calls the real libc routine.

## Dependencies
It depends on memintrinsic header macros, ASan interceptors, report, stack, suppressions, and sanitizer common memintrinsic interceptor includes.

## Integration Points
Compiler-emitted calls use `__asan_mem*`; libc interceptor wrappers use common sanitizer macros for non-Fuchsia platforms. The checks feed into ASan generic or string-function reports.

## Risks
These functions can be called during ASan initialization, so recursion and real-function availability matter. `memcpy` overlap behavior intentionally excludes `to == from`.

## Test/Build Signals
Tests should cover poisoned source and destination ranges, overlap diagnostics, disabled `replace_intrin`, early-init fallback, and Fuchsia alias behavior.
