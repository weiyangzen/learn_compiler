# Research: sources/llvm-project/compiler-rt/lib/msan/msan_new_delete.cpp

## Purpose
Provides MSan replacements for C++ global `operator new` and `operator delete` variants so C++ allocation routes through the MSan allocator and receives poisoning/origin tracking.

## Important APIs/Data Structures
Defines fake `std::nothrow_t` and `std::align_val_t` to avoid including `<new>`. Macros `OPERATOR_NEW_BODY`, `OPERATOR_NEW_BODY_ALIGN`, and `OPERATOR_DELETE_BODY` generate implementations for scalar/array, nothrow, aligned, sized, and aligned-sized new/delete overloads.

## Control Flow
New operators collect a malloc stack trace, allocate with `msan_malloc` or `msan_memalign`, and report OOM for throwing variants when allocation returns null. Delete operators collect a stack trace and call `MsanDeallocate` if the pointer is non-null.

## Dependencies
Depends on `msan.h`, interception attributes, sanitizer allocator declarations, and allocator report helpers. Compiled only when `MSAN_REPLACE_OPERATORS_NEW_AND_DELETE` is enabled.

## Integration Points
Built as the separate `clang_rt.msan_cxx` runtime by `lib/msan/CMakeLists.txt`. It connects C++ allocation syntax to the C allocator implementation in `msan_allocator.cpp`.

## Risks
The TODO notes throwing `std::bad_alloc` is not implemented; OOM currently reports/dies for non-nothrow forms. Overload coverage must track C++ ABI evolution. Fake std types must match ABI-relevant signatures without relying on the real header.

## Test/Build Signals
C++ MSan tests and instrumented libc++ tests validate operator replacement. Link coverage comes from building `clang_rt.msan_cxx` for each supported arch.
