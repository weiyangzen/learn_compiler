# Research: sources/llvm-project/compiler-rt/lib/asan/asan_stack.cpp

## Purpose
`asan_stack.cpp` implements ASan stack trace support, including malloc-context-size storage, recursion suppression during unwinding, and the public stack-printing interface.

## Important APIs/Data Structures
- Atomic `malloc_context_size` backs `SetMallocContextSize()` and `GetMallocContextSize()`.
- `ScopedUnwinding` marks the current `AsanThread` as unwinding to prevent recursive unwinder/malloc deadlocks.
- `BufferedStackTrace::UnwindImpl()` is ASan's implementation of sanitizer common stack unwinding.
- `__sanitizer_print_stack_trace()` prints the current stack.

## Control Flow
Stack unwind requests return early before ASan initialization. The implementation selects fast or slow unwind, obtains the current `AsanThread`, enters `ScopedUnwinding`, and refuses nested unwinds from the same thread. Fast unwinds require thread stack bounds; slow unwinds pass optional context and stack bounds to the generic `Unwind()` routine. MIPS additionally validates frame pointers before slow unwinding.

## Dependencies
The file depends on ASan internal state, `asan_stack.h`, thread discovery, sanitizer atomics, and sanitizer common stacktrace code.

## Integration Points
- Allocation, free, report, and poisoning history paths use macros in `asan_stack.h` that ultimately call this unwind implementation.
- `ApplyFlags()` in `asan_rtl.cpp` updates malloc context size from common flags.
- `AsanThread::isUnwinding()` prevents allocator recursion when platform unwinders allocate.

## Risks
- Returning an empty stack before initialization is intentional but can reduce diagnostics for very early failures.
- Fast unwind without a current thread cannot proceed because stack bounds are unavailable.
- The unwinding flag must be restored on every exit path to avoid permanently suppressing stack traces.

## Test/Build Signals
- Tests should cover fast and slow unwinding, nested unwinding suppression, `malloc_context_size` changes, and `__sanitizer_print_stack_trace()`.
- Platform coverage should include MIPS frame-pointer validation where relevant.
- Allocation reports should show stack depth respecting `malloc_context_size`.
