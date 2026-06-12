# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interceptors_memintrinsics.cpp

## Purpose
This file exposes TSan-aware wrappers for compiler-emitted memory intrinsics: `__tsan_memcpy`, `__tsan_memset`, and `__tsan_memmove`. These entry points let instrumented code report bulk memory reads and writes while still delegating implementation details to sanitizer_common.

## Important APIs/Data Structures
The exported C APIs are `__tsan_memcpy(void *dst, const void *src, uptr size)`, `__tsan_memset(void *dst, int c, uptr size)`, and `__tsan_memmove(void *dst, const void *src, uptr size)`. The file includes `sanitizer_common_interceptors_memintrinsics.inc`, which provides `COMMON_INTERCEPTOR_MEMCPY_IMPL`, `COMMON_INTERCEPTOR_MEMSET_IMPL`, and `COMMON_INTERCEPTOR_MEMMOVE_IMPL`.

## Control Flow
Each wrapper creates a local `ctx` placeholder and invokes the sanitizer_common implementation macro. `__tsan_memcpy` conditionally uses the memcpy-specific implementation only on platforms where memcpy and memmove are distinct; otherwise it uses memmove semantics to handle overlap conservatively. The macros perform the range access modeling and real memory operation.

## Dependencies
The file depends on `tsan_interceptors.h`, `tsan_interface.h`, and sanitizer_common's memintrinsic implementation include. It also relies on platform macro `PLATFORM_HAS_DIFFERENT_MEMCPY_AND_MEMMOVE`.

## Integration Points
The wrappers are declared in `tsan_interface.h` and are typically referenced by compiler instrumentation or runtime lowering of memory intrinsics. They connect bulk memory operations to the same `MemoryAccessRange` machinery used by explicit interceptor implementations.

## Risks
Because behavior is macro-driven, changes in sanitizer_common can alter TSan semantics indirectly. Incorrect platform distinction between memcpy and memmove could cause wrong behavior for overlapping ranges. The local `ctx` is intentionally unused by this file but must match the macro contract.

## Test/Build Signals
Build signals include successful inclusion of sanitizer_common memintrinsic macros and exported symbol availability. Tests should cover copied source reads, destination writes, zero-sized operations, overlapping memmove, and platform paths where memcpy aliases memmove.
