# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7724.c

## Purpose
This file implements the SH7724 clock tree. It adds an FLL root, a fixed divide-by-3 helper clock, reparentable DIV6 clocks with parent-kick support, a large MSTP gate table, and broad `clkdev` mappings.

## Important APIs/data structures
- Root and helper clocks: `r_clk`, `extal_clk`, `fll_clk`, `pll_clk`, `div3_clk`, plus external inputs `sh7724_fsimcka_clk`, `sh7724_fsimckb_clk`, and `sh7724_dv_clki`.
- `fll_recalc()`, `pll_recalc()`, `div3_recalc()`, and `div4_kick()`: key rate/control callbacks.
- `div4_clks[]`, parent arrays for reparenting, `div6_clks[]`, and `mstp_clks[HWBLK_NR]`.
- `lookups[]`: device bindings for timers, SCI, MSIOF, I2C, MMC, Ethernet, USB, SDHI, CEU, VEU, LCDC, and more.
- `arch_clk_init()`: full registration routine using `sh_clk_div6_reparent_register()`.

## Control flow
- `arch_clk_init()` chooses the PLL parent between `fll_clk` and `extal_clk`, registers main clocks, publishes the lookup table, and registers DIV4, reparentable DIV6, and MSTP groups.
- Recalc callbacks compute FLL/PLL/div3 rates from current registers.
- `div4_kick()` performs hardware synchronization when certain parent/divider updates need to take effect.
- Reparentable DIV6 clocks can switch among parent arrays defined in this file.

## Dependencies
- SH clock framework, reparent-capable DIV6 support, raw register access, and clkdev.
- Correct mapping between parent arrays, divider registers, and hardware-block gates.
- Device names elsewhere in the kernel matching the `lookups[]` strings.

## Integration points
- Selected only for SH7724 systems.
- Broadly consumed by networking, multimedia, storage, USB, and serial drivers through `clkdev` bindings.
- Clock-parent flexibility matters for audio/video-related clocks and external input pins.

## Risks
- This is one of the most structurally complex clock files in the set; parent reconfiguration bugs are plausible.
- The additional kick/reparent logic introduces race or sequencing risk compared with simpler SH4A clock trees.
- Lookup-table drift can break one subsystem while leaving the rest seemingly intact.

## Test/build signals
- Build signal is successful SH7724 clock-backend compilation and registration of reparent-capable DIV6 clocks.
- Runtime validation should include at least one reparented functional clock plus ordinary serial/timer/peripheral clocks.
- Audio/video clocking issues or devices stuck behind MSTP gates are key regression signals.

