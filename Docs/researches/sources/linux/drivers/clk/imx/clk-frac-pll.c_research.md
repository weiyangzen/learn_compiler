# Research: sources/linux/drivers/clk/imx/clk-frac-pll.c

## Purpose
Implements the fractional PLL found on i.MX8M SoCs, handling power, lock, fractional rate computation, and divider reload handshakes.

## Important APIs/Data Structures
`struct clk_frac_pll` stores the base register address. The exported constructor `imx_clk_hw_frac_pll()` registers ops for prepare/unprepare, `recalc_rate`, `determine_rate`, and `set_rate`.

## Control Flow
Prepare clears powerdown and waits for lock, while unprepare sets powerdown. Rate calculation reads output, integer, and fractional divider fields from `PLL_CFG0/1`; rate setting computes `divfi`/`divff`, writes both fields, forces output-div to zero, asserts `PLL_NEWDIV_VAL`, waits for `PLL_NEWDIV_ACK`, then clears the reload bit.

## Dependencies
Depends on MMIO polling helpers, bitfield macros, the i.MX shared clock header, and the common clock framework.

## Integration Points
Used by i.MX8M SoC clock trees as a reusable PLL primitive. The implementation assumes the output divider remains fixed at divide-by-2 for simpler rate math.

## Risks
The fixed output-divider assumption simplifies the code but narrows flexibility. `clk_wait_ack()` skips waiting when the PLL is powered down or bypassed, so callers need to understand when hardware can legitimately ignore a reload request.

## Test/Build Signals
Exported constructor symbol is the build signal. Runtime validation is lock acquisition, successful ACK polling during rate changes, and correct PLL output rates versus requested values.
