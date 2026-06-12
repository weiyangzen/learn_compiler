# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_memintrinsics.inc

## Purpose
This include file defines common interceptors for memory intrinsic functions such as `memset`, `memmove`, `memcpy`, ARM EABI memory routines, and `bzero` variants.

## Important APIs/data structures
The main extension points are `COMMON_INTERCEPTOR_MEMSET_IMPL`, `COMMON_INTERCEPTOR_MEMMOVE_IMPL`, and `COMMON_INTERCEPTOR_MEMCPY_IMPL`, which tools may override before inclusion. Exported initialization is through `__sanitizer::InitializeMemintrinsicInterceptors()`, which expands `INIT_MEMSET`, `INIT_MEMMOVE`, `INIT_MEMCPY`, `INIT_AEABI_MEM`, `INIT___BZERO`, and `INIT_BZERO`.

## Control flow
Each interceptor first handles the early-runtime case by calling internal memory helpers if `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED` is true. Otherwise it enters the interceptor, conditionally marks source and destination ranges according to `common_flags()->intercept_intrin`, then tail-calls the real libc implementation. `memcpy` may route through the `memmove` implementation on platforms where those functions are aliases. ARM EABI wrappers normalize their argument order into the common implementations.

## Dependencies
The file depends on `interception/interception.h`, `sanitizer_platform_interceptors.h`, `common_flags`, `internal_memset`, `internal_memmove`, `REAL`, `ASSIGN_REAL`, `COMMON_INTERCEPT_FUNCTION`, and platform switches for Apple, Windows64, and AIX alias behavior.

## Integration points
It is included by sanitizer-specific interceptor translation units that provide the common interceptor macros. Tools can use the standalone `InitializeMemintrinsicInterceptors` when they do not initialize the full common interceptor set.

## Risks
Incorrect alias handling for `memcpy` and `memmove` can corrupt memory or recurse. The file assumes the including tool supplies all required macros consistently. Early-runtime paths intentionally bypass sanitizer range checks, so initialization ordering is important.

## Test/build signals
Relevant signals are interceptor tests for intrinsic reads/writes, disabled `intercept_intrin`, ARM EABI symbols, Apple alias behavior, Windows64/AIX builds, and early initialization paths before common interceptors are fully ready.
