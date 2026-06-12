# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_aarch64.S

## Purpose
This AArch64 assembly file intercepts `setjmp`, `_setjmp`, `sigsetjmp`, and non-Apple `__sigsetjmp` so TSan can record the caller stack pointer before libc captures the jump buffer.

## Important APIs/Data Structures
The important external runtime hook is hidden `__tsan_setjmp`. The file declares real libc function pointer storage symbols such as `real_setjmp`, `real__setjmp`, `real_sigsetjmp`, and `real___sigsetjmp` in interception namespace mangling. It uses sanitizer assembly macros for symbol names, CFI, BTI, and no-exec-stack metadata.

## Control Flow
Each interceptor saves frame/link registers and incoming arguments, computes the previous frame's SP, calls `__tsan_setjmp(sp)`, restores arguments and frame state, then tail-branches to the real libc routine through GOT-loaded function pointers or Apple libc symbols. Sigsetjmp variants preserve both `env` and `savesigs`.

## Dependencies
The file depends on `sanitizer_common/sanitizer_asm.h` and `builtins/assembly.h`. Apple and non-Apple symbol addressing differ under preprocessor branches.

## Integration Points
The C++ platform code later uses saved setjmp metadata and longjmp stack extraction to keep shadow stacks consistent across non-local jumps. Interception runtime initializes the real function pointer storage used by the tail branches.

## Risks
ABI mistakes in saved registers, stack alignment, CFI, BTI, or GOT addressing would corrupt setjmp behavior. Apple symbol names differ from ELF interception storage. Pointer authentication and longjmp mangling are handled in platform C++ code, so this file must pass the correct caller SP.

## Test/Build Signals
Signals include successful AArch64 assembly on Apple and ELF targets, setjmp/sigsetjmp functional tests, longjmp over instrumented frames, and unwind correctness through CFI.
