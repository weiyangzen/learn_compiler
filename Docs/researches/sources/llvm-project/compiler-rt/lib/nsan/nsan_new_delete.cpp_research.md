# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_new_delete.cpp

## Purpose
This file intercepts C++ global `operator new` and `operator delete` variants so C++ allocations use the NSan allocator and shadow metadata policy.

## Important APIs/Data Structures
It defines fake `std::nothrow_t` and `std::align_val_t` to avoid including `<new>`. Intercepted APIs include scalar and array `operator new`, nothrow new, aligned new, aligned nothrow new, scalar and array delete, nothrow delete, sized delete, aligned delete, aligned nothrow delete, and sized aligned delete.

## Control Flow
`OPERATOR_NEW_BODY` calls `nsan_malloc`; aligned variants call `nsan_memalign`. Throwing variants report out-of-memory through sanitizer allocator reporting if allocation returns null. Delete variants call `NsanDeallocate` when the pointer is non-null and ignore size/alignment parameters.

## Dependencies
The file depends on interception attributes, NSan allocator declarations, sanitizer allocator reporting, and sanitizer common allocation definitions.

## Integration Points
C++ program allocations flow through this file when linked with the NSan runtime. It shares the allocator backend with C malloc interceptors and therefore the same shadow clearing and metadata semantics.

## Risks
The fake standard-library declarations must remain ABI-compatible enough for operator signatures. Sized/aligned delete ignores size and alignment, relying on allocator metadata. Incorrect `NOEXCEPT` or signature coverage could let some allocation forms bypass NSan.

## Test/Build Signals
Build linkage with C++ tests validates operator definitions. Runtime tests should allocate through `new`, `new[]`, aligned new, and nothrow forms, then verify allocation metadata and shadow invalidation behavior.
