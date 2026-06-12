# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7757.c

## Purpose
This file implements the SH7757 clock backend with a simple EXTAL-to-PLL root, three DIV4 clocks, a small MSTP gate set, and device lookups for SDHI, RIIC, TMU, SCI, USB, MMC, and RSPI.

## Important APIs/data structures
- `extal_clk` and `pll_clk`, with `pll_recalc()` choosing multiplier 24 or 16 from `MODE_PIN0`.
- `clks[]`, `div4_clks[]`, `mstp_clks[MSTP_NR]`, and `lookups[]`.
- `div4_div_mult_table` / `div4_table`: divisor definitions for the three DIV4 outputs.
- `arch_clk_init()`: root registration and backend setup entry point.

## Control flow
- `pll_recalc()` consults a mode pin to determine the PLL multiplier.
- `arch_clk_init()` registers the root clocks, publishes `clkdev` bindings, then registers DIV4 and MSTP clock groups.
- Peripherals acquire their clocks later through the lookup table.

## Dependencies
- SH clock framework, clkdev, raw mode-pin access, and FRQCR/MSTPCR definitions.
- Exact matching between lookup strings and driver IDs.

## Integration points
- Selected for SH7757 via the SH4A makefile.
- Provides the clock handles used by SDHI, RIIC, TMU, SCI, USBHS, MMC, and RSPI drivers.
- Mode-pin decoding links board strap settings to all derived clock rates.

## Risks
- Small file size does not reduce impact; a wrong mode-pin interpretation skews the whole clock tree.
- The comment notes the P clock stays enabled for host-PC use, so power-management changes around that gate are sensitive.
- Shared MSTP gate for multiple RIIC instances means one gating mistake affects all of them.

## Test/build signals
- Build signal is successful SH7757 clock backend registration.
- Runtime validation should check both clock-rate selection paths if possible and verify representative peripheral probes.
- Regressions would appear as wrong bus/peripheral speeds or missing clock bindings for specific devices.

