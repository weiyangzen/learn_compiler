# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_ppc64.S

## Purpose
This PPC64 assembly file implements setjmp-family interception for TSan. Unlike the other assembly stubs, it emulates enough of libc setjmp/sigsetjmp behavior directly so it can call `__tsan_setjmp` and still preserve the caller's TOC, link register, stack pointer, and nonvolatile registers correctly.

## Important APIs/Data Structures
The file includes `tsan_ppc_regs.h` for register-number macros. The key runtime hook is hidden `__tsan_setjmp`. It defines `_setjmp`, `setjmp`, `__sigsetjmp`, and `sigsetjmp`, handling ELFv1 OPD and ELFv2 entry styles through `_CALL_ELF`.

## Control Flow
`_setjmp` saves LR, TOC, original `r3`, and the caller SP, computes a mangled SP using the glibc guard at `-28696(r13)`, materializes a TOC for the interceptor call, calls `__tsan_setjmp`, then writes the jmp_buf itself: mangled caller SP, TOC, mangled LR, condition register, nonvolatile GPR/FPR/VMX registers, VRSAVE, and mask-saved flag. `setjmp` branches to `_setjmp`. `__sigsetjmp` follows the same pattern but stores the signal-mask flag, and `sigsetjmp` branches to it.

## Dependencies
The file depends on PPC64 ABI details, glibc pointer mangling, TOC/OPD handling, and register macros from `tsan_ppc_regs.h`.

## Integration Points
The saved setjmp information supports TSan longjmp handling. Because real libc setjmp cannot be tail-called without losing the TOC, this file is tightly coupled to jmp_buf layout and platform ABI.

## Risks
This is highly ABI-sensitive. Any jmp_buf offset, nonvolatile register list, TOC materialization, or pointer-mangling offset error can break all setjmp users on PPC64. ELFv1/ELFv2 branches must both remain valid.

## Test/Build Signals
Signals include PPC64 little- and big-endian assembly, setjmp/sigsetjmp functional tests, vector/FPR preservation tests if available, and longjmp over instrumented frames.
