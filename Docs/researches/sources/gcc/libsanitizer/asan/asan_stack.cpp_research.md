# Research: sources/gcc/libsanitizer/asan/asan_stack.cpp

## Purpose
`asan_stack.cpp` implements ASan-specific stack trace collection behavior, including runtime-configurable malloc stack depth and recursion protection while unwinding.

## Important APIs/data structures
- `malloc_context_size` atomic controls the capture depth used by malloc/free tracing.
- `SetMallocContextSize(u32)` and `GetMallocContextSize()`.
- `ScopedUnwinding`: small RAII helper that marks an `AsanThread` as currently unwinding to avoid reentrant unwinder-induced allocator problems.
- `__sanitizer::BufferedStackTrace::UnwindImpl(...)`: ASan override for actual stack unwinding.
- Public interface export: `__sanitizer_print_stack_trace()`.

## Control flow
Callers request stack capture through macros in `asan_stack.h`, which eventually invoke `BufferedStackTrace::UnwindImpl`. That method clears `size`, exits immediately if ASan is not initialized, normalizes the fast/slow unwinding request through `StackTrace::WillUseFastUnwind`, retrieves the current `AsanThread`, and enters `ScopedUnwinding`. If another unwind is already in progress on the thread, the call is dropped to prevent recursion.

For fast unwinding, the method only unwinds when a current thread object is available, using recorded stack bounds. For slow unwinding, it optionally rejects invalid MIPS frame pointers and then calls `Unwind(...)` with either thread bounds or zero bounds when no thread metadata is available.

## Dependencies
- `asan_internal.h` for initialization checks and shared runtime facilities.
- `asan_thread.h` for per-thread unwind state and stack bounds.
- `sanitizer_common/sanitizer_atomic.h` and `sanitizer_stacktrace` infrastructure.

## Integration points
- All ASan stack-trace capture macros ultimately depend on this implementation.
- Malloc, free, report generation, and interceptor code use the configured malloc context size set here.
- The unwind recursion bit on `AsanThread` protects against deadlocks when libc unwinding allocates memory.

## Risks
- If `GetCurrentThread()` is unavailable, fast unwinding produces no stack rather than a degraded stack, which can reduce diagnostic quality.
- The unwind-suppression mechanism favors safety over completeness; deeply nested report paths may silently truncate trace collection.
- The MIPS-specific frame validity check shows architecture-specific fragility in unwinder assumptions.

## Test/build signals
- `__sanitizer_print_stack_trace()` provides a direct smoke-test entry point.
- Successful builds require `BufferedStackTrace::UnwindImpl` to match sanitizer-common expectations for an out-of-line override.
- Runtime tests around malloc context depth, recursive reporting, and fast/slow unwind flags are the natural validation signals.
