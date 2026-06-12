# Research: sources/linux/arch/x86/math-emu/reg_add_sub.c

## Purpose
Implements the high-level x87 add and subtract semantics for the emulator, including tag decoding, special-value rules, denormal handling, and rounding-mode-dependent signed-zero behavior.

## Important APIs/Data Structures
- Exports `FPU_add()` and `FPU_sub()`.
- Uses the internal helper `add_sub_specials()` for zero, infinity, denormal, and other non-fast-path cases.
- Operates on `FPU_REG` stack slots, x87 tag values, and the x87 control word.

## Control Flow
- The fast path handles two valid finite inputs by comparing signs and magnitudes, then dispatching to `FPU_u_add()` or `FPU_u_sub()`.
- Exact cancellation creates a zero result whose sign is chosen from the rounding mode, matching x87 behavior.
- Non-fast paths normalize `TAG_Special` through `FPU_Special()`, convert denormals with `FPU_to_exp16()`, and delegate NaNs to `real_2op_NaN()`.
- `add_sub_specials()` covers zero propagation, pseudo-denormal cleanup, infinity rules, and invalid `inf - inf`.

## Dependencies
- Includes `exception.h`, `reg_constant.h`, `fpu_emu.h`, `control_w.h`, and `fpu_system.h`.
- Depends on low-level kernels `FPU_u_add()` and `FPU_u_sub()` plus stack/tag helpers such as `FPU_copy_to_regi()`, `FPU_settagi()`, and exception helpers.

## Integration Points
- This file sits at the instruction-semantics layer between opcode handlers and the unsigned arithmetic kernels.
- It updates in-place x87 stack destinations and tag state, so callers can treat it as the authoritative add/sub implementation.

## Risks
- Special-case behavior is spread between the fast path and `add_sub_specials()`, so semantic changes need synchronized updates.
- Exact-zero sign selection is rounding-mode-dependent and easy to regress.
- The denormal path explicitly trades strict 80486 stack-image compatibility for simpler conversion.

## Test/Build Signals
- No file-local tests.
- Confidence comes from x87 arithmetic regression coverage and internal `PARANOID` checks in related assembly kernels.
