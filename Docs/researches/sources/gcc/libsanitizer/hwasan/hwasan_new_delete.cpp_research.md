# Research: sources/gcc/libsanitizer/hwasan/hwasan_new_delete.cpp

## Purpose
This file implements C++ `operator new`/`delete` interposition for HWASan builds that replace the global allocation operators, while preserving Android ABI compatibility when interception is intentionally disabled there.

## Important APIs/Data Structures
The implementation is largely macro-driven: `OPERATOR_NEW_BODY`, `OPERATOR_DELETE_BODY`, aligned and nothrow variants, and the weak exported operator overloads. It also declares local stand-ins for `std::nothrow_t` and `std::align_val_t` to avoid pulling in `<new>`.

## Control Flow
When `HWASAN_REPLACE_OPERATORS_NEW_AND_DELETE` is true, the operator bodies gather allocation stack traces and route requests to `hwasan_malloc`, `hwasan_memalign`, or `hwasan_free`, reporting OOM for throwing forms. On Android fallback builds, the same operator symbols are kept but simply forward to plain `malloc`/`free` to maintain ABI compatibility with older runtime releases. The file then emits the full family of sized, array, aligned, and nothrow overloads as weak interceptor symbols.

## Dependencies
It depends on `hwasan.h`, `interception/interception.h`, sanitizer allocator report helpers, and standard C headers.

## Integration Points
These operators are the C++ language-level front door into the allocator in `hwasan_allocator.cpp`. Their presence also depends on compile-time policy in `hwasan.h` and build flags enabling interceptor replacement.

## Risks
Global operator replacement is ABI-sensitive, especially across C++ standard-library variants. The Android compatibility branch highlights that symbol presence matters even when true interception semantics are disabled.

## Test/Build Signals
Build guards `HWASAN_REPLACE_OPERATORS_NEW_AND_DELETE` and `__ANDROID__` are the clearest signals. Linkage of the operator overload set, especially aligned and sized deletes, is an important C++ runtime compatibility test.
