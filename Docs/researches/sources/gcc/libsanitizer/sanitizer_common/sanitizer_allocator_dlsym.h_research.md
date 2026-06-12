# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_dlsym.h

## Purpose
This header implements a bootstrap allocator wrapper used when sanitizer initialization itself needs `dlsym` and cannot safely recurse into the normal, not-yet-initialized allocator/interceptor stack.

## Important APIs/data structures
- `template <typename Details> struct DlSymAllocator`.
- Front-end methods: `Use`, `PointerIsMine`, `Allocate`, `Callocate`, `Free`, `Realloc`, `ReallocArray`, and `GetSize`.
- Detail hooks: `Details::UseImpl()`, `Details::OnAllocate(...)`, and `Details::OnFree(...)`.

## Control flow
`Use()` and `PointerIsMine()` are disabled on Fuchsia and otherwise delegate to the detail predicate or internal allocator ownership check. Allocation methods use the internal allocator APIs, verify that returned pointers come from the primary internal allocator, and invoke detail hooks so the caller can register or unregister extra roots.

## Dependencies
It depends on `sanitizer_allocator_internal.h`, allocator checks, and sanitizer internal definitions.

## Integration points
`lsan_interceptors.cpp` uses this template through `DlsymAlloc` to survive early `dlsym`-driven allocations and to register those allocations as temporary root regions. The template is otherwise generic enough for other sanitizer bootstrap paths.

## Risks
This path deliberately bypasses the normal allocator frontend, so it can hide or alter bookkeeping relative to ordinary allocations. It also assumes bootstrap allocations come from the internal allocator’s primary region, which is enforced with `CHECK` and will hard-fail if that assumption changes.

## Test/build signals
The Fuchsia short-circuit is the clearest platform-specific build signal. Runtime tests should cover allocation, reallocation, and hook side effects during initialization-time interception when the normal allocator is not yet safe to use.
