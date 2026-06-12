# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_mips64.S

## Purpose
This MIPS64 assembly file intercepts `setjmp`, `_setjmp`, `sigsetjmp`, and `__sigsetjmp` so TSan can observe the stack pointer associated with non-local jump buffers.

## Important APIs/Data Structures
The key runtime hook is hidden `__tsan_setjmp`. The file defines global libc symbol interceptors directly and declares real function pointer storage in the interception namespace. It manages MIPS `$gp`, `$t9`, `$sp`, `$fp`, `$ra`, and argument registers explicitly.

## Control Flow
Each interceptor allocates a stack frame, saves registers and arguments, reconstructs the GOT pointer, passes stack information to `__tsan_setjmp`, restores arguments and `$gp`, loads the real libc target into `$t9`, restores the frame, and tail-jumps through `$t9`. Sigsetjmp variants save both `jmp_buf` and `savesig`.

## Dependencies
The file uses MIPS64 assembly directives and conventions, including `.set noreorder`, delay slots, `%gp_rel`, and direct `.type`/`.size` annotations.

## Integration Points
The C++ TSan runtime uses the recorded setjmp stack data when longjmp unwinds instrumented frames. The interception layer must initialize the real libc function pointer variables referenced by the assembly.

## Risks
MIPS GOT and delay-slot handling is fragile. Incorrect `$gp` restoration or stack-frame sizing would break the tail call to libc. The file assumes the build only targets MIPS64.

## Test/Build Signals
Signals include MIPS64 assembly success, setjmp/sigsetjmp and longjmp tests, and runtime tests that confirm instrumented frames are not left on the shadow stack after longjmp.
