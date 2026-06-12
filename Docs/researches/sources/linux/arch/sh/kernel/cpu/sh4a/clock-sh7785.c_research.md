# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7785.c

## Purpose
Defines the full SH7785 clock tree for the older SuperH clock framework: root/extal, PLL, multiple `DIV4` domains, and a sizeable `MSTP` gate set used to feed serial, timer, audio, DMA, DU, and miscellaneous peripheral blocks.

## Important APIs/Data Structures
- `extal_clk` is the root oscillator clock with a board-overridable default of 33.333333 MHz.
- `pll_recalc()` and `pll_clk` derive PLL frequency from `MODE_PIN4`, switching between x36 and x72 multipliers.
- `div4_clks[]` and `div4_table` model the SH7785 `FRQMR1` divider-controlled domains such as peripheral, bus, DDR, SHyway, DU, and CPU clocks.
- `mstp_clks[]` describes the gate bits in `MSTPCR0` and `MSTPCR1`.
- `lookups[]` maps both generic clock names and device-specific `fck` aliases to the instantiated clocks.

## Control Flow
`arch_clk_init()` registers the root clocks first, publishes `clkdev` lookups, then registers the `DIV4` clocks and `MSTP` gates in sequence. The PLL rate is calculated lazily from mode pins, and all downstream rates or gates inherit from that registered hierarchy.

## Dependencies
Depends on the SH clock framework macros such as `SH_CLK_DIV4` and `SH_CLK_MSTP32`, on `<cpu/sh7785.h>` for `test_mode_pin(MODE_PIN4)`, and on generic `clkdev` lookup support. `cpufreq.h` is included because CPU-frequency consumers depend on this hierarchy even though the file itself does not implement a governor.

## Integration Points
Device integration happens almost entirely through `lookups[]`: SCI ports receive `fck` clocks, timers bind to `sh-tmu.*`, and blocks like SSI, MMCIF, DMAC, DU, and HSPI resolve named gates. Platform code can also override the root `extal` rate with `clk_set_rate()`.

## Risks
The hierarchy is hard-coded around specific register layouts and mode-pin semantics; different board strap configurations or silicon revisions could invalidate the PLL multiplier assumption. A missing or incorrect `clkdev` alias would not fail compilation but would break the corresponding peripheral at probe time.

## Test/Build Signals
Build success depends on SH7785 platform support plus the legacy SH clock framework. Runtime signals include successful registration of `DIV4` and `MSTP` clocks and correct peripheral probe/baud behavior for consumers listed in `lookups[]`.
