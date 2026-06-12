# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_new_delete.cpp

## Purpose
`dfsan_new_delete.cpp` intercepts C++ global new/delete operators so C++ heap allocation uses DFSan's allocator and shadow-clearing policy.

## Important APIs/Data Structures
- Provides fake `std::nothrow_t` and `std::align_val_t` declarations to avoid including `<new>`.
- `OPERATOR_NEW_BODY` forwards ordinary allocation to `dfsan_malloc()`.
- `OPERATOR_NEW_BODY_ALIGN` forwards aligned allocation to `dfsan_memalign()`.
- `OPERATOR_DELETE_BODY` forwards non-null pointers to `dfsan_deallocate()`.
- Implements scalar and array new/delete, nothrow overloads, aligned overloads, sized delete overloads, and aligned+sized delete overloads.

## Control Flow
Every operator new variant allocates through the DFSan allocator. Throwing variants report out-of-memory through sanitizer_common if allocation returns null; nothrow variants return null. Every delete variant ignores size/alignment arguments and deallocates the pointer if non-null.

## Dependencies
- Uses `dfsan.h` allocator wrappers.
- Uses interception attributes from `interception/interception.h`.
- Uses sanitizer_common allocator reporting for OOM diagnostics.

## Integration Points
- Complements libc allocation interceptors in `dfsan_interceptors.cpp`.
- Ensures C++ runtime and instrumented C++ code receive heap memory with DFSan shadow state managed by `dfsan_allocator.cpp`.

## Risks
- The TODO notes throwing `std::bad_alloc` is not implemented; throwing new currently reports OOM rather than following full C++ exception semantics.
- Fake standard types must remain ABI-compatible enough for symbol signatures.
- Sized and aligned delete overloads ignore size/alignment, so allocator metadata must be authoritative.

## Test/Build Signals
- C++ DFSan tests should cover ordinary, array, nothrow, aligned, and sized delete forms.
- Link tests verify these global operator symbols interpose correctly without including `<new>`.
