# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_s390x.S

## Purpose
This s390x assembly file defines hidden trampoline interceptors for `setjmp`, `_setjmp`, `sigsetjmp`, and `__sigsetjmp`. It forwards each intercepted call to TSan-aware C entry points.

## Important APIs/data structures
The `TSAN_INTERCEPTOR_SETJMP` macro emits `ASM_SYMBOL_INTERCEPTOR(symbol)` functions. Each function saves the return address register, calls `__tsan_setjmp`, restores the return address, and branches to the real symbol through `ASM_SYMBOL(symbol)@PLT`.

## Control flow
The wrapper adjusts the stack, stores `%r14`, calls `__tsan_setjmp`, restores `%r14`, repairs the stack pointer, and jumps to libc's implementation. `ASM_HIDDEN(__tsan_setjmp)` declares the runtime helper expected to handle TSan bookkeeping before the real setjmp executes.

## Dependencies
It depends on `sanitizer_common/sanitizer_asm.h`, the s390x ABI, and external runtime helper `__tsan_setjmp`. It also depends on PLT resolution for the underlying libc functions.

## Integration points
This file supplies the s390x-specific part of TSan setjmp interception and plugs into compiler-rt's interceptor symbol naming convention.

## Risks
Register preservation and stack adjustment must match the ABI exactly. A wrong branch target or missing hidden helper breaks process startup or setjmp behavior. Since the wrapper jumps rather than calls the real function, unwinding and return-address expectations are sensitive.

## Test/build signals
s390x assembly compilation and link resolution of `__tsan_setjmp` are immediate signals. Runtime tests that exercise setjmp/longjmp under TSan on s390x validate the interceptor behavior.
