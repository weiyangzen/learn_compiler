# Research: sources/linux/arch/x86/math-emu/reg_compare.c

## Purpose
Implements x87 floating-point comparison semantics, including ordered/unordered compares, condition-code updates, and the P6-era `fcomi`/`fucomi` EFLAGS-setting instructions.

## Important APIs/Data Structures
- Internal `compare()` computes the relation between `st(0)` and another operand and returns `COMP_*` flags.
- Exports `FPU_compare_st_data()` plus instruction entry points such as `fcom_st()`, `fcompst()`, `fcompp()`, `fucom_()`, `fucomp()`, `fucompp()`, `fcomi_()`, `fcomip()`, `fucomi_()`, and `fucomip()`.
- Uses status-word bits from `status_w.h` and `FPU_EFLAGS` updates for `*comi`.

## Control Flow
- `compare()` first classifies specials: zero, denormal, infinity, and NaN, including signaling-NaN detection and unsupported-format handling.
- For finite values it handles sign differences immediately, converts denormals to exp16 form if needed, then compares exponent and significand magnitude.
- Wrapper functions translate `COMP_*` results into x87 condition-code bits or CPU EFLAGS, optionally popping stack entries on `fcomp*`/`fucomp*`.
- Ordered and unordered variants differ mainly in how quiet NaNs affect exception signaling.

## Dependencies
- Includes `fpu_system.h`, `exception.h`, `fpu_emu.h`, `control_w.h`, and `status_w.h`.
- Depends on `FPU_Special()`, `FPU_to_exp16()`, `setcc()`, `denormal_operand()`, stack-pop helpers, and EFLAGS definitions.

## Integration Points
- This file is the bridge between the emulator’s value-comparison logic and architected x87/CPU flag side effects.
- The compare result encoding (`COMP_A_gt_B`, `COMP_NaN`, etc.) is shared with `status_w.h`.

## Risks
- x87 compare rules around NaNs, denormals, and empty stack slots are subtle; behavior diverges intentionally between ordered and unordered forms.
- The code updates both x87 status flags and architectural EFLAGS, so mistakes have user-visible effects outside the emulator state block.
- Several branches preserve specific 80486 quirks, which makes cleanup/refactoring risky.

## Test/Build Signals
- No direct tests in the file.
- Behavior is usually validated through x87 compare instruction tests and broader exception-handling coverage.
