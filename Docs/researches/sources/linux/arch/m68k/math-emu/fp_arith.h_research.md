# Research: sources/linux/arch/m68k/math-emu/fp_arith.h

## Purpose
This header declares the arithmetic entry points implemented by `fp_arith.c` for the m68k floating-point emulator.

## Important APIs/Data Structures
The file declares monadic sign/magnitude helpers (`fp_fabs`, `fp_fneg`), general arithmetic and comparison primitives (`fp_fadd`, `fp_fsub`, `fp_fcmp`, `fp_ftst`, `fp_fmul`, `fp_fdiv`, `fp_fsglmul`, `fp_fsgldiv`), and rounding/scaling/remainder helpers (`fp_fmod`, `fp_frem`, `fp_fint`, `fp_fintrz`, `fp_fscale`). All operate on `struct fp_ext *dest, *src`.

## Control Flow
There is no executable flow in the header. Its role in control flow is contractual: assembly dispatch code in `fp_scan.S` and other C modules know which arithmetic symbol to call based on these declarations.

## Dependencies
The header assumes `struct fp_ext` is visible from surrounding includes, typically through `fp_emu.h` or `<asm/math-emu.h>`. It also depends on `fp_arith.c` providing matching definitions.

## Integration Points
`fp_scan.S` is the main consumer, mapping decoded opcodes onto these function names. `fp_log.c` also includes this header because `fp_fsqrt()` reuses basic arithmetic routines during Newton iteration.

## Risks
The header itself is straightforward, but any signature drift between declarations and definitions would break the delicate asm/C calling convention used by the emulator. Because every routine shares the same two-pointer interface, dispatch mistakes are easy to compile yet semantically wrong.

## Test/Build Signals
Build signal: C and assembly components compile and link cleanly with these prototypes in scope. There are no direct runtime signals here beyond successful dispatch to the declared arithmetic kernels.
