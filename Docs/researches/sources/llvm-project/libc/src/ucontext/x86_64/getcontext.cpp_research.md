# Research: sources/llvm-project/libc/src/ucontext/x86_64/getcontext.cpp

## Purpose
Captures an x86_64 user context into `ucontext_t`, including signal mask, general registers, stack/instruction pointers, and floating-point state.

## Important APIs/Data Structures
`LLVM_LIBC_FUNCTION(int, getcontext, (ucontext_t *ucp))` is a naked function using inline assembly, `SYS_rt_sigprocmask`, `sigset_t`, and `ucontext_t` offsets.

## Control Flow
Assembly saves the current signal mask with `rt_sigprocmask`, stores general-purpose registers, computes the return instruction pointer and stack pointer, saves floating-point registers with `fxsaveq`, clears `%rax` for the apparent return value, and returns.

## Dependencies
Direct includes are `src/ucontext/getcontext.h`, `include/llvm-libc-types/ucontext_t.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `hdr/types/size_t.h`, `include/llvm-libc-macros/signal-macros.h`, `sys/syscall.h`.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/ucontext/x86_64/getcontext.cpp`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
Offset constants must match the platform `ucontext_t` layout exactly. Naked assembly is ABI-sensitive and difficult for sanitizers/unwinders to reason about.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/ucontext/x86_64/getcontext.cpp` and focused libc tests that exercise the covered API paths and edge cases.
