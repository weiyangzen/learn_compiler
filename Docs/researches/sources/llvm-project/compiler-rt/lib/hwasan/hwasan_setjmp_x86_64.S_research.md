# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_setjmp_x86_64.S

## Purpose

`hwasan_setjmp_x86_64.S` provides HWAddressSanitizer setjmp interception for x86_64 when interceptors are enabled. It implements assembly wrappers for `setjmp` and `sigsetjmp` so the runtime can preserve the caller context without compiler-generated stack or return-address changes.

## Important APIs and Data Structures

The exported symbols are `ASM_WRAPPER_NAME(setjmp)` and `ASM_WRAPPER_NAME(sigsetjmp)`. The assembly also emits interceptor trampolines and aliases for `sigsetjmp`, `__sigsetjmp`, `setjmp`, and `_setjmp`. The implicit data structure is the platform `jmp_buf` layout: callee-saved registers, caller stack pointer, and return address are stored in fixed 8-byte slots.

## Control Flow

`setjmp` clears `%esi` and jumps into the shared `sigsetjmp` body, making it equivalent to `sigsetjmp(env, 0)`. The shared body saves `%rbx`, `%rbp`, `%r12` through `%r15`, stores the caller stack pointer as `rsp + 8`, records the return address from the top of the stack, and tail-jumps to `__sigjmp_save`.

## Dependencies

The file depends on `sanitizer_common/sanitizer_asm.h`, `sanitizer_platform.h`, x86_64 System V register conventions, the sanitizer wrapper/trampoline macros, and libc's `__sigjmp_save`.

## Integration Points

HWASan interceptor code uses this assembly in place of C wrappers because setjmp semantics require exact caller-frame preservation. `hwasan_type_test.cpp` checks that HWASan's internal jmp buffer definitions fit the platform buffers.

## Risks

The fixed buffer offsets are ABI-sensitive. Any x86_64 libc `jmp_buf` layout change, CET behavior, or incorrect trampoline aliasing can corrupt nonlocal jumps. The file also explicitly notes Intel CET as a TODO.

## Test/Build Signals

Build signals are successful assembly on x86_64 with `HWASAN_WITH_INTERCEPTORS`. Runtime signals are correct `setjmp`/`sigsetjmp` behavior under HWASan, valid unwinding, and no executable stack requirement due to `NO_EXEC_STACK_DIRECTIVE`.
