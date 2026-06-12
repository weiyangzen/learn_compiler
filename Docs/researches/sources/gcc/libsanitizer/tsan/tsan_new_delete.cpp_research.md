# Research: sources/gcc/libsanitizer/tsan/tsan_new_delete.cpp

## Purpose
This file intercepts C++ global `new` and `delete` operators and routes them through ThreadSanitizer’s allocator tracking, including aligned and nothrow forms.

## Important APIs/Data Structures
- Allocation macros `OPERATOR_NEW_BODY` and `OPERATOR_NEW_BODY_ALIGN`.
- Deallocation macro `OPERATOR_DELETE_BODY`.
- Exported operators cover scalar/array `new`, `new[]`, aligned forms, nothrow forms, sized delete, and aligned delete overloads.
- Core helpers: `user_alloc`, `user_memalign`, `user_free`, `invoke_malloc_hook`, `invoke_free_hook`, `InternalAlloc`, `InternalFree`.

## Control Flow
- Each `new` overload first checks `in_symbolizer()` and uses the internal allocator in that special case.
- Normal allocation enters `SCOPED_INTERCEPTOR_RAW`, allocates through the TSan user allocator wrapper, reports OOM for throwing forms, invokes malloc hooks, and returns the pointer.
- Each delete overload ignores null, bypasses to `InternalFree` during symbolizer use, invokes free hooks, and then frees through `user_free`.
- Sized and aligned delete overloads currently share the same behavior as unsized deletes; the extra parameters exist for ABI completeness.

## Dependencies
- Interception declarations from `interception.h`.
- Sanitizer allocator and reporting helpers from sanitizer common.
- TSan interceptors and runtime headers `tsan_interceptors.h` and `tsan_rtl.h`.

## Integration Points
- C++ programs compiled against TSan use these operators when the runtime interposes the global allocation symbols.
- This file is the C++ counterpart to the C/POSIX allocator interceptors in `tsan_interceptors_posix.cpp` and the allocator implementation in `tsan_mman.cpp`.

## Risks
- OOM behavior differs between throwing and nothrow forms; mistakes here would change language-level semantics.
- The code assumes symbolizer allocations must never reenter ordinary intercepted allocation paths.
- Correct mangled-name tagging in `SCOPED_INTERCEPTOR_RAW` is required for accurate interceptor bookkeeping.

## Test/Build Signals
- The wide overload coverage is a signal that ABI compatibility with modern C++ operator sets, including aligned allocation, is important.
- The TODO about `std::bad_alloc` shows that the current OOM path is intentionally incomplete relative to ideal C++ behavior.

