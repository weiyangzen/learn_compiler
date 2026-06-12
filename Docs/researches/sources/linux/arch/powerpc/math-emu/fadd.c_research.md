# Research: sources/linux/arch/powerpc/math-emu/fadd.c

## Purpose
Adds two emulated double-precision operands with soft-fp and packs the result back as double.

## Important APIs/Data Structures
__FPU_FPSCR`-driven soft-fp macros are the important API surface: `FP_DECL_D`, `FP_UNPACK_DP`, `FP_ADD_D`, and `__FP_PACK_D`. The logical data structures are the unpacked soft-fp operand/result triples A, B, and R.

## Control Flow
The helper unpacks both operands, performs `FP_ADD_D`, packs the result to `frD`, and returns `FP_CUR_EXCEPTIONS` so the dispatcher can update FPSCR and trap state.

## Dependencies
Depends on `asm/sfp-machine.h`, `math-emu/soft-fp.h`, and `math-emu/double.h`.

## Integration Points
Called by `do_mathemu()` for the `FADD` opcode.

## Risks
Behavior is only as accurate as the soft-fp configuration macros. Because the leaf delegates exception recording to the caller, any mismatch in return-flag handling upstream changes architectural results.

## Test/Build Signals
Built in full emulation mode. No dedicated leaf test in the listed subset.
