# Research: sources/linux/drivers/clk/mmp/clk-mix.c

## Purpose
- Implements a combined mux+divider clock for MMP hardware where parent selection and divisor must be programmed together.

## Important APIs/Data Structures
- `struct mmp_clk_mix` holds register layout, optional clock tables, divider/mux lookup tables, type selection, and locking.
- `struct mmp_clk_mix_reg_info` describes register addresses, field widths/shifts, and the frequency-change bit.
- `mmp_clk_register_mix()` copies configuration, infers hardware type V1/V2/V3, and registers `mmp_clk_mix_ops`.

## Control Flow
- Helper functions convert between hardware field values and logical mux/div values, including table-driven and flag-driven encodings.
- `mmp_clk_mix_determine_rate()` searches either a caller-provided legal-rate table or all parent/divisor combinations to find the closest achievable rate.
- `_set_rate()` writes mux/div fields according to one of three hardware protocols; V2 polls for the frequency-change request bit to clear, V3 splits control and select registers.
- `set_rate`, `set_parent`, `set_rate_and_parent`, `get_parent`, and `recalc_rate` all route through those helpers.

## Dependencies
- Uses common clock provider APIs plus shared MMP macros and data structures from `clk.h`.

## Integration Points
- SoC-specific clock files use it for SDH, CCIC, GPU, and other peripherals that cannot be modeled as independent mux and divider clocks.

## Risks
- V2 hardware can time out and returns `-EBUSY`; callers need to handle failed frequency changes.
- If software tables do not match real hardware-legal encodings, `determine_rate` may advertise rates that later reject with `-EINVAL`.

## Test/Build Signals
- Build signal: reusable helper with no standalone probe path.
- Runtime signal: logs `"cannot do frequency change"` on V2 timeout and returns standard clock framework errors for invalid parent/divisor combinations.
