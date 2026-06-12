# Research: sources/llvm-project/libcxx/src/include/aligned_alloc.h

## Purpose
This header provides libc++ internal aligned allocation and deallocation helpers used by library allocation routines when aligned allocation support is available.

## Important APIs and Data Structures
The APIs are `void* __libcpp_aligned_alloc(size_t alignment, size_t size)` and `void __libcpp_aligned_free(void* ptr)`, both compiled only under `_LIBCPP_HAS_LIBRARY_ALIGNED_ALLOCATION`.

## Control Flow
MSVCRT-like targets call `_aligned_malloc` and `_aligned_free`. Non-Android or Android API 28+ targets call C `aligned_alloc`, rounding `size` up to a multiple of `alignment` before allocation and guarding against wraparound by passing the original size if rounding wrapped. Older Android targets call `posix_memalign` and return the result pointer, which remains null on failure.

## Dependencies
The header depends on libc++ config and `<cstdlib>`. It relies on platform allocation APIs selected by `_LIBCPP_MSVCRT_LIKE`, `__ANDROID__`, and `__ANDROID_API__`.

## Integration Points
This is a low-level backend for libc++ allocation code; callers that need general allocation usually use higher-level libc++ allocation helpers. The free function must pair with the allocation strategy for the active platform.

## Risks
The helper assumes callers pass a valid alignment value. Size rounding depends on power-of-two alignment semantics and must avoid wraparound. Mixing allocation and deallocation families would be fatal, so platform guards must match exactly.

## Test and Build Signals
Tests should allocate and free multiple alignments and sizes, including sizes not divisible by alignment and small sizes with large alignment. Build coverage should include MSVCRT-like, modern Android, older Android, and POSIX configurations.
