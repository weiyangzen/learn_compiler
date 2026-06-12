# Research: sources/linux/arch/x86/math-emu/fpu_asm.h

## Purpose
Defines assembler-side ABI and layout macros shared by the math emulator's handwritten assembly files.

## Important APIs/Data Structures
Key macros are `PARAM1` through `PARAM7` for stack-argument access, `SIGL_OFFSET`, `SIG`, `SIGL`, `SIGH`, and `EXP(x)` for `FPU_REG` field offsets, plus `EXCEPTION` as an alias for `FPU_exception`.

## Control Flow
There is no executable logic. The header's role is to keep all assembly helpers synchronized on calling convention and register-layout offsets.

## Dependencies
Depends only on `<linux/linkage.h>` and the assumption of the 32-bit stack-frame ABI used by the emulator assembly.

## Integration Points
Included by assembly helpers such as `div_small.S`, `div_Xsig.S`, and `mul_Xsig.S`, and also indirectly via `fpu_emu.h` when compiling assembler sources.

## Risks
If these offsets or parameter macros drift from the C-side structure layout or calling convention, every assembly helper becomes subtly wrong. Because the breakage would still assemble, this header is a high-leverage correctness point.

## Test/Build Signals
No tests are local. Successful assembly and correct cross-language linkage are the only practical signals this header is consistent.
