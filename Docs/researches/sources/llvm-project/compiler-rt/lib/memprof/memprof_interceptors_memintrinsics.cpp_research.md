# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_interceptors_memintrinsics.cpp

## Purpose
Implements MemProf interceptors for memory intrinsic callbacks emitted by compiler instrumentation. It records memory read/write ranges for memcpy, memmove, memset, and related intrinsic forms.

## Important APIs/Data Structures
Important APIs and macros include `MEMPROF_MEMCPY_IMPL`, `MEMPROF_MEMSET_IMPL`, `MEMPROF_MEMMOVE_IMPL`, `COMMON_INTERCEPTOR_MEMCPY_IMPL`, `COMMON_INTERCEPTOR_MEMSET_IMPL`, `COMMON_INTERCEPTOR_MEMMOVE_IMPL`, the sanitizer_common memintrinsic interceptor include, and exported `__memprof_memcpy`, `__memprof_memset`, and `__memprof_memmove`.

## Control Flow
The flow for copy-like operations records reads from the source and writes to the destination before or around delegating to the real memory operation. Set-like operations record writes over the destination range. These callbacks make bulk memory operations visible to MemProf's shadow counters.

## Dependencies
Depends on MemProf mapping/access macros, interceptor declarations, and sanitizer common intrinsic interception conventions.

## Integration Points
Integrates with compiler-generated instrumentation and libc interceptors so bulk memory operations update the same shadow memory as scalar `__memprof_load` and `__memprof_store` callbacks.

## Risks
Risks include overlapping range handling, double-counting when compiler and libc interceptors both instrument an operation, and missing variants for platform-specific intrinsics.

## Test/Build Signals
Build signals are inclusion in `MEMPROF_SOURCES`. Tests should call memcpy, memmove, memset, and compiler-emitted intrinsics on profiled allocations and verify access counts change as expected.

