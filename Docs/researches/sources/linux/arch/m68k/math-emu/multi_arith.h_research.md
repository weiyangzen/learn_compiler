# Research: sources/linux/arch/m68k/math-emu/multi_arith.h

## Purpose
This header supplies the specialized multi-precision integer arithmetic primitives used by the software FPU to manipulate extended-precision mantissae.

## Important APIs/Data Structures
Key helpers are `fp_denormalize`, `fp_overnormalize`, `fp_addmant`, `fp_addcarry`, `fp_submant`, `fp_multiplymant`, `fp_dividemant`, and `fp_putmant128`. Macro helpers include `fp_mul64`, `fp_div64`, `fp_add64`, `fp_addx96`, `fp_sub64`, and `fp_sub96c`. The important data structures are `struct fp_ext`, `union fp_mant64`, and `union fp_mant128`.

## Control Flow
There is no standalone control-flow entry point, but the inline helpers each encode specific mantissa transformations. `fp_denormalize()` shifts mantissae right by a requested count while preserving sticky information in `lowmant`. `fp_overnormalize()` finds the first set bit and shifts a mantissa left to restore the implicit leading one. Addition/subtraction helpers propagate carries across the split mantissa fields. `fp_multiplymant()` expands a 64x64 multiply into a 128-bit result. `fp_dividemant()` implements a custom long-division style quotient builder for 64-bit mantissae. `fp_putmant128()` re-packs a normalized 128-bit temporary back into the `struct fp_ext` representation, again preserving sticky bits.

## Dependencies
Dependencies are `fp_emu.h` for FPSR exception helpers and `struct fp_ext`, plus m68k instructions such as `mulu.l`, `divu.l`, `bfffo`, and `bfextu` used inside inline asm.

## Integration Points
`fp_arith.c` is the direct consumer of these helpers for `fadd`, `fmul`, `fdiv`, and the single-precision-specialized arithmetic paths. The functions are purposely narrow and tuned to emulator needs rather than general-purpose big integer code.

## Risks
These routines are heavily tuned and architecture-specific. They rely on exact mantissa layout, on inline asm side effects, and on assumptions such as normalized high bits before division. Because they are headers with inline code, bugs can be replicated into every consuming compilation unit without an obvious centralized call trace.

## Test/Build Signals
Build signal: successful compilation of `fp_arith.c` with the inline asm accepted by the target toolchain. Runtime signals are accurate mantissa arithmetic, especially around denormals, carry propagation, and quotient generation in multiply/divide-heavy FPU operations.
