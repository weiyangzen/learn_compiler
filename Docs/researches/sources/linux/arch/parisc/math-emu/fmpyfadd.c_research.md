# Research: sources/linux/arch/parisc/math-emu/fmpyfadd.c

## Purpose
Implements PA-RISC fused floating-point multiply-add emulation for double and single precision, including the negated-product variants. The file handles the arithmetic core that `fpudispatch.c` uses for major opcode `0x2e`.

## Important APIs/Data Structures
Exported arithmetic entry points: `dbl_fmpyfadd()`, `dbl_fmpynfadd()`, `sgl_fmpyfadd()`, `sgl_fmpynfadd()`.
Key data representations: `dbl_floating_point`, `sgl_floating_point`, split-word temporaries such as `resultp1..resultp4`, exponent trackers like `mpy_exponent` and `result_exponent`, and IEEE exception return codes such as `OPC_2E_INVALIDEXCEPTION`.
The implementation relies heavily on macros from `float.h`, `sgl_float.h`, and `dbl_float.h` for classification, normalization, rounding, denormal handling, and flag/trap updates.

## Control Flow
Each routine first copies source operands into local word-sized temporaries, derives the sign of the multiply result, and computes a tentative multiply exponent. It then front-loads IEEE special-case handling: signaling/quiet NaNs, infinity times zero, infinity plus opposite-signed infinity, denormal inputs, and early zero/infinity returns.
For finite operands, the code normalizes significands, performs a widened multiply into multiword temporaries, aligns the addend against the product exponent, and then executes an add/subtract path depending on operand signs and magnitudes. The tail path normalizes the fused result, rounds according to the emulated status register, and returns underflow/overflow/inexact combinations through PA-RISC specific exception codes while also mutating sticky flags when traps are masked.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`, `dbl_float.h`.
The file depends on status/exception macros defined elsewhere, including trap-enable tests, flag setters, mantissa shifters, quiet-NaN constructors, and exponent wrapping helpers. It assumes the calling layer passes the architectural floating-point status word pointer.

## Integration Points
This file is called from `decode_2e()` in [fpudispatch.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/parisc/math-emu/fpudispatch.c). It writes results back into the emulated FPU register array supplied by the dispatcher and returns opcode-family-specific exception codes that the trap path can translate into architectural state updates.
Its macro contract is shared with the non-fused math-emulation files, so any change here must stay consistent with the bit-layout helpers in [sgl_float.h](/home/sansha-2/Github/learn_compiler/sources/linux/arch/parisc/math-emu/sgl_float.h) and the analogous double helpers.

## Risks
The routines are long, duplicated across precision and negate variants, and use K&R-style definitions for some functions, which raises maintenance risk. The fused path mixes multiword alignment, cancellation, normalization, and exception signaling, so off-by-one mistakes in guard/sticky handling or exponent rebiasing can silently corrupt IEEE compliance.
Because the status pointer is mutated indirectly through macros, reasoning about exact flag side effects is harder than in a function-based design.

## Test/Build Signals
Build signal: successful compilation of the PARISC math-emulation objects with old-style function definitions and macro-heavy arithmetic.
Behavioral signals: FP assist tests that exercise fused multiply-add edge cases, especially NaN propagation, infinity/zero invalid cases, cancellation near underflow, and exact-vs-inexact trap behavior.
