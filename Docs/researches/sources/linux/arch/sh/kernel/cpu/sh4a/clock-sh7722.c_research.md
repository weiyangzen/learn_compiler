# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7722.c

## Purpose
This file defines the SH7722 clock tree, including DLL/PLL roots, DIV4 clocks, fixed-enable and reparentable DIV4 clocks, one DIV6 video clock, MSTP gates, and `clkdev` bindings for the SoC peripherals.

## Important APIs/data structures
- Root clocks `r_clk`, `extal_clk`, `dll_clk`, `pll_clk` with `dll_recalc()` and `pll_recalc()`.
- `div4_clks[]`, `div4_enable_clks[]`, `div4_reparent_clks[]`, `div6_clks[]`, and `mstp_clks[HWBLK_NR]`.
- `lookups[]`: device-name to clock mappings for timers, SCI, SDHI, USBF, SIU, CEU, LCDC, and more.
- `arch_clk_init()`: initialization routine that also chooses the PLL parent.

## Control flow
- `arch_clk_init()` selects `pll_clk.parent` from mode pins, registers root clocks, publishes lookup bindings, and then registers the DIV4, DIV6, and MSTP groups.
- The recalc callbacks read hardware registers to derive DLL and PLL rates.
- Consumers access clock handles later through the registered `clkdev` table.

## Dependencies
- SH clock framework APIs, raw register access, clkdev, and mode-pin helpers.
- Correct SH7722 register definitions and `HWBLK_*` enumeration alignment.

## Integration points
- Used only for SH7722 through the SH4A makefile.
- Device strings in `lookups[]` must match the surrounding platform drivers exactly.
- The setup file and drivers for SH7722 expect this backend to have enabled necessary functional and module-stop clocks.

## Risks
- The combination of normal DIV4, always-enabled DIV4, and reparentable DIV4 clocks increases structural complexity.
- `HWBLK_*` indexing errors could bind the wrong MSTP gate to a device.
- Parent-selection mistakes alter all downstream rates.

## Test/build signals
- Build signal is successful SH7722 clock-backend linkage.
- Runtime validation should cover root-rate selection, serial/timer clocks, and at least one multimedia peripheral binding.
- Lookup or MSTP mistakes typically surface as driver probe failures or stuck clocks.

