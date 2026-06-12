# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_stack.cpp

## Purpose
Implements MemProf stack trace sizing, stack unwinding, and the exported stack-printing helper. It customizes sanitizer_common `BufferedStackTrace::UnwindImpl` for MemProf.

## Important APIs/Data Structures
Important APIs include `SetMallocContextSize`, `GetMallocContextSize`, `BufferedStackTrace::UnwindImpl`, and `__sanitizer_print_stack_trace`. The atomic `malloc_context_size` stores the active allocation-stack depth.

## Control Flow
The flow stores the requested malloc context size during initialization, then stack macros in `memprof_stack.h` call `Unwind` with fast or slow unwind settings. `UnwindImpl` chooses the unwind path and strips runtime frames; the exported print helper captures and prints the current stack.

## Dependencies
Depends on `memprof_stack.h`, sanitizer atomic operations, stacktrace support, and common flags controlling fast unwind behavior.

## Integration Points
Integrates with allocation interceptors, pthread interceptors, allocator metadata stack ids in StackDepot, diagnostics, and runtime check callbacks in `memprof_rtl.cpp`.

## Risks
Risks include too-small context sizes reducing profile attribution quality, frame-pointer-dependent fast unwinding, incorrect PC/BP/context inputs, and stack stripping hiding useful frames.

## Test/Build Signals
Build signals are successful override/linkage of `BufferedStackTrace::UnwindImpl`. Tests should compare fast/slow unwinding, malloc context size limits, and `__sanitizer_print_stack_trace` output.

## Additional Notes
Additional notes: Fast unwinding is only attempted when a current MemProf thread exists, because it needs thread stack top and bottom bounds. If the runtime is not initialized, `UnwindImpl` returns an empty stack, preventing early startup recursion from producing misleading traces.
