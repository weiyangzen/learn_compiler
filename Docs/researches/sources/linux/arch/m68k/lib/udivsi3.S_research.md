# Research: sources/linux/arch/m68k/lib/udivsi3.S

## Purpose
This assembly file provides the exported `__udivsi3` helper used when m68k code needs 32-bit unsigned division on CPUs that either lack a suitable compiler-emitted sequence or need a libgcc-style runtime routine in the kernel image.

## Important APIs/Data Structures
The only externally visible API is `__udivsi3`, exported with `EXPORT_SYMBOL`. The file also defines register and symbol prefix macros such as `SYM`, `REG`, and `IMM` so the same body can assemble across m68k toolchain prefix conventions. The implementation uses `d0` for the dividend/result, `d1` for the divisor, and `d2` as scratch or divisor backup.

## Control Flow
The non-ColdFire path first loads divisor and dividend from the stack. If the divisor fits in 16 bits it performs a two-stage `divu` sequence across the high and low halves of the dividend. If the divisor is larger, it repeatedly right-shifts divisor and dividend until a 16-bit divide is possible, performs a tentative quotient, reconstructs the product with `mulu`, and decrements the quotient if the reconstructed product overshoots the original dividend. The ColdFire path switches to a non-restoring division loop that shifts the partial remainder/quotient pair for 32 iterations and conditionally subtracts the divisor.

## Dependencies
The file depends on m68k assembler semantics, optional ColdFire preprocessor defines, and `<linux/export.h>` for symbol export. The generic path assumes availability of classic 680x0 `divu` and `mulu` instructions; the ColdFire branch avoids the unavailable divide sequence by using an explicit algorithm.

## Integration Points
Kernel code does not call this file directly in normal C source; it is linked as an arithmetic runtime helper that compiler-generated code or other low-level support routines can reference. `umodsi3.S` explicitly depends on it for quotient calculation before reconstructing a remainder.

## Risks
The algorithm is extremely register- and ABI-sensitive: stack offsets, preserved register handling, and the quotient-correction logic must match the calling convention exactly. Division-by-zero handling is not explicit here, so behavior is inherited from the generated call site and underlying instruction semantics. The ColdFire and non-ColdFire branches are logically separate, which raises maintenance risk if only one path is exercised.

## Test/Build Signals
Build signal: successful assembly and export of `__udivsi3` for both classic and ColdFire configurations. Functional signals would come from arithmetic-heavy kernel code and from any users of `__umodsi3`, since incorrect quotient generation would surface as broken remainder reconstruction there too.
