# Research: sources/linux/arch/mips/math-emu/sp_div.c

## Purpose
This file implements single-precision IEEE754 div for the MIPS software FPU path.

## Important APIs/Data Structures
The exported entry point is `ieee754sp_div`. It relies on the unpacking/classification macros from `ieee754sp.h` such as `COMPXSP`, `COMPYSP`, `EXPLODEXSP`, `FLUSHXSP`, and the shared packer `ieee754sp_format()`.

## Control Flow
`ieee754sp_div` clears per-operation exception state, explodes both operands into sign/exponent/mantissa fields, handles NaN/infinity/zero/denormal class-pair cases through a `CLPAIR` switch, then performs the real `division` in extended-precision scratch space before repacking with `ieee754sp_format()`. For non-special operands it shifts both mantissas into rounding space, performs a restoring division loop that builds the quotient bit by bit, sets a sticky remainder bit, normalizes the quotient, and hands the sign/exponent/mantissa triple to the common formatter.

## Dependencies
This code depends on the internal single-precision packing helpers, shared CSR/exception helpers, and the special-value constructors declared in the IEEE754 headers. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
The function is called by CP1 emulation paths that decode scalar single-precision arithmetic instructions. Its exception bits feed the per-thread emulated FCSR, and `me-debugfs.c` can surface the resulting instruction counts and IEEE754 exception counters.

## Risks
Most of the complexity is in special-value ordering and exact sign handling for zero results. A small mistake in denormal normalization, sticky-bit generation, or NaN precedence would silently desynchronize software-emulated results from real hardware FP behavior.

## Test/Build Signals
Build confidence comes from compiling the math-emulation library and linking the symbol into the MIPS FPU emulator. Runtime confidence comes from CP1 instruction emulation, exception-flag accounting, and any selftests or userspace workloads that compare emulated arithmetic against hardware expectations.
