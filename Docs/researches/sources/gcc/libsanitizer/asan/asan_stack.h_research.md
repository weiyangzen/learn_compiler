# Research: sources/gcc/libsanitizer/asan/asan_stack.h

## Purpose
`asan_stack.h` is the private ASan header that defines stack-trace capture helpers and the malloc-context-size interface used throughout the runtime.

## Important APIs/data structures
- Constant: `kDefaultMallocContextSize = 30`.
- Functions: `SetMallocContextSize(u32)` and `GetMallocContextSize()`.
- Stack-trace helper macros:
  - `GET_STACK_TRACE(max_size, fast)`
  - `GET_STACK_TRACE_FATAL(pc, bp)`
  - `GET_STACK_TRACE_FATAL_HERE`
  - `GET_STACK_TRACE_THREAD`
  - `GET_STACK_TRACE_MALLOC`
  - `GET_STACK_TRACE_FREE`
  - `PRINT_CURRENT_STACK()`
- Types pulled in from dependencies: `BufferedStackTrace`, `StackTrace`, and `AsanThread`.

## Control flow
This header mainly packages stack-trace capture policy into macros. For small trace depths (`max_size <= 2`), `GET_STACK_TRACE` avoids a full unwind and records the current PC and caller PC directly. For larger depths, it invokes `stack.Unwind(...)` with the current PC and frame pointer. The remaining macros specialize that general helper for fatal errors, malloc/free contexts, thread creation, or ad hoc printing.

## Dependencies
- `asan_flags.h` and `sanitizer_common/sanitizer_flags.h` for fast-unwind policy flags.
- `asan_thread.h` because unwinding is thread-aware.
- `sanitizer_common/sanitizer_stacktrace.h` for `BufferedStackTrace`.

## Integration points
- Report generation, interceptors, allocator tracing, and thread creation all include and use these macros.
- `GET_STACK_TRACE_MALLOC` ties allocator stack capture depth to `GetMallocContextSize()`, which is populated from runtime flags in `asan_rtl.cpp`.
- The “retrieve stack trace as early as possible” note shapes interceptor placement and helps keep ASan internals out of user-facing traces.

## Risks
- Because these are macros, evaluation context matters; they inject a local `BufferedStackTrace stack` variable and depend on current-frame/caller macros being valid.
- Short-trace fast paths intentionally trade completeness for lower overhead.
- Any mismatch between this header’s expectations and `BufferedStackTrace::UnwindImpl` semantics can affect many subsystems at once.

## Test/build signals
- Header inclusion across many runtime translation units is a basic compile signal.
- Stack formatting and interceptor tests indirectly validate the macro policy encoded here.
- The small-depth shortcut path is a distinct behavior worth coverage because it bypasses the full unwinder.
