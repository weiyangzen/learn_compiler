# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/aligned_alloc.h

## Purpose
Provides libc++ internal wrappers for allocating and freeing aligned raw storage across platform allocation APIs.

## Important APIs/Data Structures
`__libcpp_aligned_alloc(size_t alignment, size_t size)` returns aligned storage, and `__libcpp_aligned_free(void*)` releases it. The implementations select Windows `_aligned_malloc/_aligned_free` or POSIX/C aligned allocation paths based on configuration.

## Control Flow
Allocation dispatches at compile time: Windows uses `_aligned_malloc`, POSIX-like targets use `posix_memalign`, and targets with C11 `aligned_alloc` can use that API. Freeing mirrors the allocation family so the matching deallocator is used.

## Dependencies
Depends on `__config`, `cstddef`, and `cstdlib`; platform macros determine whether `posix_memalign`, `aligned_alloc`, or Windows aligned allocation is used.

## Integration Points
Called by libc++ allocation internals when an allocation request has alignment requirements beyond ordinary `operator new` handling.

## Risks
Allocator/deallocator pairing is platform-specific. C11 `aligned_alloc` requires size constraints, while `posix_memalign` reports errors by status code; both paths must normalize failure to a null pointer for callers.

## Test/Build Signals
Build signals are successful compilation on Windows, POSIX, and freestanding-like configurations. Test signals include aligned pointer addresses, null failure behavior, zero/large sizes, invalid alignments where applicable, and freeing through the paired wrapper.
