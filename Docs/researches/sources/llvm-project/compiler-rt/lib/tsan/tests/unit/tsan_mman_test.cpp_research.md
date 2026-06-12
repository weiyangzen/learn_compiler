# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_mman_test.cpp

## Purpose
This file tests TSan memory management wrappers for internal allocation, user allocation, realloc, usable size, stats, and aligned allocation APIs.

## Important APIs/data structures
It uses `InternalAlloc`, `InternalFree`, user allocator wrappers such as `user_alloc`, `user_free`, `user_realloc`, and sanitizer allocator interface APIs for usable size and ownership checks.

## Control flow
Tests allocate and free internal memory, allocate user blocks, reallocate with content preservation expectations, verify usable-size behavior, inspect allocator stats, and validate `valloc`, `memalign`, `posix_memalign`, and `aligned_alloc`.

## Dependencies
It depends on `tsan_mman.h`, `tsan_rtl.h`, sanitizer allocator interface, gtest, and standard limits.

## Integration points
TSan runtime metadata, reports, stack traces, and sync objects all use these allocators. Heap report location tracking relies on user allocator metadata.

## Risks
Alignment and usable-size behavior vary by platform and allocator configuration. Realloc tests must avoid assuming more than the allocator contract provides.

## Test/build signals
Passing mman tests indicates allocator wrappers, metadata integration, and alignment APIs are healthy.
