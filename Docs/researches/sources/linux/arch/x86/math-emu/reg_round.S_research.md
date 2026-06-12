# Research: sources/linux/arch/x86/math-emu/reg_round.S

## Purpose
Implements the emulator’s core rounding engine for arithmetic results, including precision-control handling, rounding-mode handling, denormal creation, and overflow/underflow exception signaling.

## Important APIs/Data Structures
- Exports `FPU_round()` for C callers.
- Also exposes internal jump targets `fpu_reg_round` and `fpu_Arith_exit` that assembly arithmetic kernels tail-jump into.
- Uses local flags `FPU_bits_lost` and `FPU_denormal` plus control-word masks from `control_w.h`.

## Control Flow
- Entry reconstructs the significand/extension triple and checks whether the exponent is already below `EXP_UNDER`, in which case it synthesizes a denormal or marks unmasked underflow handling.
- Chooses target precision from the control word (`24`, `53`, or `64` bits) and then applies the active rounding mode (`nearest`, `up`, `down`, or `chop`).
- Records whether precision was lost upward or downward, renormalizes if rounding overflowed the significand, and then stores the final significand/exponent back to the destination register.
- Final paths set precision, overflow, and underflow exceptions or masked denormal results exactly at the point architectural state becomes visible.

## Dependencies
- Includes `fpu_emu.h`, `exception.h`, and `control_w.h`.
- Calls `set_precision_flag_up()`, `set_precision_flag_down()`, `arith_overflow()`, and `EXCEPTION(EX_Underflow)` handling paths.

## Integration Points
- Every major arithmetic kernel (`reg_u_add.S`, `reg_u_sub.S`, `reg_u_mul.S`, `reg_u_div.S`, `wm_sqrt.S`) depends on this file’s extension-bit contract and jump entry points.
- `FPU_round()` is also used by higher-level C code when a finished `FPU_REG` needs architecture-visible rounding.

## Risks
- This file encodes much of the emulator’s IEEE/x87 behavior in hand-written assembly; even small edits can alter exception order, denormal behavior, or signed rounding.
- The code assumes callers provide extension bits with a very specific three-valued meaning relative to half an LSB.
- `PECULIAR_486` branches intentionally preserve quirky historical behavior and make “simplification” dangerous.

## Test/Build Signals
- No dedicated tests in the file.
- Indirectly validated by nearly all arithmetic instruction tests, especially those covering precision control, masked underflow, and rounding-mode corner cases.
