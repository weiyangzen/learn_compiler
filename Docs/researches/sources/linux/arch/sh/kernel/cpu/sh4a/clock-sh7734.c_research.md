# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7734.c

## Purpose
This file defines the SH7734 clock framework backend, using an EXTAL root, a PLL multiplier chosen from mode-register bits, DIV4-derived core clocks, MSTP gates, and a large peripheral lookup table.

## Important APIs/data structures
- `extal_clk` and `pll_clk` with `pll_recalc()` based on `MODEMR`.
- `main_clks[]`, `div4_clks[]`, `mstp_clks[MSTP_NR]`, and `lookups[]`.
- `div4_div_mult_table` / `div4_table`: encode the supported divider set.
- `arch_clk_init()`: registers root clocks, lookup table, DIV4 clocks, and MSTP clocks.

## Control flow
- `pll_recalc()` reads `MODEMR` and chooses a multiplier of 12 or 16 depending on the boot mode.
- `arch_clk_init()` registers the two main clocks, adds the `clkdev` table, then registers DIV4 and MSTP clocks.
- Peripheral drivers later resolve clocks by the IDs listed in `lookups[]`.

## Dependencies
- SH clock framework, clkdev, raw register access, and frequency-register definitions like `FRQMR1`.
- Stable `MSTP_*` indexing across the gate array and lookup table.
- Driver naming consistency for all referenced devices.

## Integration points
- Used for SH7734-class systems and covers a wide peripheral set including I2C, SCI, TMU, SSI, USB, video input, MMC/SDHI, CAN, ADC, MTU, Ethernet, RTC, and others.
- Probe/setup code elsewhere depends on these clock IDs and MSTP gates being present.
- Mode-register interpretation connects boot strapping directly to runtime clock rates.

## Risks
- The PLL formula is simple but entirely mode-register dependent, so boot-strap interpretation mistakes have global effect.
- The lookup table is large and vulnerable to device-name drift.
- Gate arrays spanning MSTPCR0/1/3 increase the chance of index/register mismatches.

## Test/build signals
- Build signal is successful SH7734 clock-backend compilation.
- Runtime validation should verify both mode-register clock-rate selection and clock lookup for representative peripherals.
- Misclocked bus/peripheral behavior or missing probes are the primary regression symptoms.

