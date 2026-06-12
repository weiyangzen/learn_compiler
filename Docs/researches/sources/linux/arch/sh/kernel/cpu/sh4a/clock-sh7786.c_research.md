# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7786.c

## Purpose
Provides the SH7786 clock hierarchy for the legacy SuperH clock layer, including oscillator and PLL roots, `DIV4` domains, and a broad `MSTP` gate map for serial, timers, SD, USB, PCIe, Ethernet, and display-related hardware.

## Important APIs/Data Structures
- `extal_clk` is the board-provided oscillator clock with a default 33.333333 MHz rate.
- `pll_recalc()` interprets `sh_mv.mv_mode_pins()` and picks x64 or x32 PLL multiplication depending on boot mode.
- `div4_clks[]` describes derived peripheral, DU, DDR, bus, SHyway, and CPU clocks from `FRQMR1`.
- `mstp_clks[]` models gate bits across `MSTPCR0` and `MSTPCR1`.
- `lookups[]` publishes the tree to device drivers through generic names and per-device `fck` bindings.

## Control Flow
`arch_clk_init()` registers oscillator and PLL roots, installs lookup aliases, then registers the divider clocks and gated clocks if earlier steps succeeded. The actual PLL multiplier is computed from mode pins at runtime, so all downstream frequencies adapt to the selected hardware mode.

## Dependencies
Uses the legacy SH clock framework helpers from `<asm/clock.h>` and `<asm/freq.h>`, and depends on the machine-vector hook `sh_mv.mv_mode_pins()` to decode hardware mode configuration. `clkdev` aliases connect this architecture file to peripheral drivers.

## Integration Points
Peripherals integrate through `lookups[]`: SCI and TMU instances consume `fck`, while SDIF, USB, PCIe, Ethernet, DU, SSI, I2C, and HSPI use named functional clocks. The published root aliases `extal` and `pll_clk` also expose board-level tuning points.

## Risks
The PLL selection logic assumes only the documented mode-pin ranges are used; any future or undocumented strap combination would still collapse to one of two multipliers. Because many devices are wired through named lookups rather than DT data, alias drift would show up only at runtime during probe failures or timing issues.

## Test/Build Signals
Build signal is successful compilation with SH7786 clock support and no unresolved clock symbols. Runtime signals are correct registration of `DIV4`/`MSTP` clocks and working peripheral probes for serial, timers, USB, PCIe, Ethernet, and display blocks.
