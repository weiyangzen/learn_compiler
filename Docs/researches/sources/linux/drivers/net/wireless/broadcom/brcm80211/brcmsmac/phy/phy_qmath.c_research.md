# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.c

## Purpose
This file implements fixed-point helper routines used by Broadcom PHY code for saturated arithmetic, normalization, shifts, and base-10 logarithm conversion without floating-point support.

## Important APIs/Data Structures
- `qm_mulu16()` multiplies two unsigned 16-bit values and returns the upper 16 bits of the 32-bit product.
- `qm_muls16()` multiplies signed 16-bit fixed-point values, shifts by 15, and handles the `0x8000 * 0x8000` saturation case.
- `qm_add32()`, `qm_add16()`, and `qm_sub16()` provide saturated add/subtract behavior for signed 32-bit and 16-bit values.
- `qm_shl32()`, `qm_shl16()`, and `qm_shr16()` implement bounded signed shifts, using repeated saturated doubling for left shifts.
- `qm_norm32()` counts redundant sign bits in a 32-bit signed value.
- `qm_log10()` computes `log10(N)` and its Q-format using `log_table`, interpolation, `LOG10_2`, and the arithmetic helpers.

## Control Flow
Most helpers are straight-line arithmetic with overflow checks. Shift helpers clamp requested shift counts to 31 or 15 bits, then either repeatedly double through the saturated add helper or right-shift by the inverse amount. `qm_log10()` normalizes the input, adjusts the input Q-format, extracts a table index and interpolation offset from the normalized value, computes log2, converts it to log10, normalizes again, and returns both the fixed-point value and output Q-format through pointer arguments.

## Dependencies
- Includes `phy_qmath.h`, which supplies declarations and pulls in `<types.h>`.
- Relies on fixed-width integer aliases such as `u16`, `s16`, `u32`, and `s32`.
- Uses only local static constants for the logarithm table and conversion factors.

## Integration Points
- `phy_lcn.c` includes `phy_qmath.h` and calls `qm_log10()`, `qm_shr16()`, and `qm_sub16()` in transmit-power and gain calculations.
- The file backs the declarations exposed by `phy_qmath.h`; other PHY code can use the helpers without depending on any runtime state.

## Risks
- `qm_log10()` assumes `N` is positive enough to normalize into the expected fixed-point range; zero or negative inputs would make the logarithm semantics questionable even though the bit operations still run.
- Saturation uses constants such as `0x80000000` and `0xffff8000` cast through signed types, so portability depends on two's-complement kernel integer behavior.
- Left shifts in `qm_norm32()` and `qm_log10()` operate on signed values; this code relies on the kernel/compiler assumptions used by this driver.
- `qm_shl32()` and `qm_shl16()` perform repeated saturated additions, so large positive shifts are intentionally bounded but not constant time.

## Test/Build Signals
- Build failures would most likely appear as missing prototypes or integer type definitions via `phy_qmath.h`.
- There are no local unit tests in this subset; practical validation comes from PHY calibration and transmit-power paths that consume these helpers.
- Edge cases worth targeted testing are signed saturation boundaries, negative shift counts, `qm_norm32(0)`, and `qm_log10()` Q-format alignment.
