# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_loongarch64.S

## Purpose
This LoongArch64 assembly file intercepts setjmp-family functions to notify TSan of the caller stack pointer before control is delegated to libc's real implementations.

## Important APIs/Data Structures
The file uses hidden `__tsan_setjmp`, interception storage for `real_setjmp`, `real__setjmp`, `real_sigsetjmp`, and `real___sigsetjmp`, plus sanitizer assembly macros for symbol decoration and CFI.

## Control Flow
Each interceptor creates a small stack frame, saves return/frame registers and incoming arguments, sets the frame pointer to the previous frame, passes that SP to `__tsan_setjmp`, restores the saved arguments and registers, loads the real libc function pointer with `la.local`, and jumps to it. The sigsetjmp paths preserve the visible `env` argument; this implementation does not separately save a `savesigs` argument in the visible code.

## Dependencies
The file depends on `sanitizer_common/sanitizer_asm.h` and LoongArch64 assembler syntax/register names.

## Integration Points
The runtime's longjmp support in platform code relies on these interceptors having registered a valid stack pointer for the jmp_buf. Interception setup must bind the real function pointer storage.

## Risks
The file has no explicit platform preprocessor guard, so build-system selection must compile it only for LoongArch64. ABI-sensitive register saves and CFI offsets must remain correct. Any mismatch with libc sigsetjmp argument preservation can corrupt calls.

## Test/Build Signals
Signals include LoongArch64 runtime assembly, setjmp/sigsetjmp behavior under TSan, longjmp stack restoration, and CFI/unwind validation.
