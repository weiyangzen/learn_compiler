# Research: sources/llvm-project/libcxx/src/pstl/libdispatch.cpp

## Purpose
This file implements libc++ PSTL backend hooks for Apple's libdispatch. It provides the primitive used to execute chunks in parallel and a simple partitioning strategy for ranges.

## Important APIs/data structures
The exported namespace is `std::__pstl::__libdispatch`. APIs are `__dispatch_apply(size_t chunk_count, void* context, void (*func)(void*, size_t)) noexcept` and `__partition_chunks(ptrdiff_t element_count) noexcept`. The returned `__chunk_partitions` structure contains `__chunk_count_`, `__chunk_size_`, and `__first_chunk_size_`.

## Control flow
`__dispatch_apply` forwards directly to `dispatch_apply_f` with `DISPATCH_APPLY_AUTO`. `__partition_chunks` selects roughly one chunk per 256 elements, with at least one chunk for positive work, computes the uniform chunk size, and lets the first chunk absorb any remainder.

## Dependencies
The file depends on libc++ PSTL backend declarations, `<dispatch/dispatch.h>`, `<__algorithm/min.h>`, and libc++ configuration/ABI annotations. It is only meaningful on platforms where libdispatch is available.

## Integration points
Parallel STL algorithms using the libdispatch backend call these functions to divide work and submit chunk callbacks. The context pointer and callback form match the C libdispatch API and avoid C++ callable ABI issues at this boundary.

## Risks
The partitioning formula can produce a chunk count of one for small ranges and a first chunk larger than others; algorithm code must handle that. Empty or negative `element_count` behavior depends on caller contracts. Linking requires libdispatch availability, so build-system gating must be correct.

## Test/build signals
Signals include PSTL parallel algorithm tests on libdispatch platforms, tests for small, empty, and non-multiple-of-256 ranges, and build/link checks that `<dispatch/dispatch.h>` and libdispatch symbols are available.
