# Research: sources/linux/arch/x86/math-emu/status_w.h

## Purpose
Defines x87 status-word bit masks plus helper enums and inline helpers used by the emulator to manage condition codes and comparison results.

## Important APIs/Data Structures
- Status-word bit macros such as `SW_C0`, `SW_C1`, `SW_C2`, `SW_C3`, `SW_Overflow`, `SW_Underflow`, and `SW_Invalid`.
- Comparison-result flags `COMP_A_gt_B`, `COMP_A_eq_B`, `COMP_A_lt_B`, `COMP_No_Comp`, `COMP_Denormal`, `COMP_NaN`, and `COMP_SNaN`.
- Inline helpers `status_word()` and `setcc()`, plus `clear_C1()` under `PECULIAR_486`.

## Control Flow
- No runtime algorithm beyond the inline helpers.
- `status_word()` reconstructs the architectural top-of-stack bits from `partial_status` and `top`.
- `setcc()` rewrites the condition-code bits in `partial_status`.

## Dependencies
- Includes `fpu_emu.h` for `PECULIAR_486`, `partial_status`, and `top`.
- Uses assembler/C dual-purpose `Const__()` wrapping so the same constants work in assembly includes.

## Integration Points
- Consumed by arithmetic, compare, and constant-load code across `math-emu`.
- The compare result flags are coupled directly to `reg_compare.c`.

## Risks
- These constants form a shared ABI between C and assembly; accidental changes ripple widely.
- `clear_C1()` intentionally differs under `PECULIAR_486`, so behavior is configuration-sensitive.

## Test/Build Signals
- Primarily a compile-time contract file.
- Breakage usually shows up as widespread behavioral regressions or compile errors in dependent C/assembly sources.
