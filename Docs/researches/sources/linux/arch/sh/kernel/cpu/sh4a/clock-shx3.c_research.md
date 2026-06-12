# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-shx3.c

## Purpose
Defines the SH-X3 clock topology for the legacy SH clock framework. It constructs the root oscillator/PLL pair, several `DIV4` domains, and a compact `MSTP` gating table for serial, timer, front-end, debug, and DMA-related blocks.

## Important APIs/Data Structures
- `extal_clk` is the fixed external input clock, defaulting to 16.666666 MHz.
- `pll_recalc()` hard-codes the SH-X3 PLL1 multiplier to x72.
- `div4_clks[]` creates the peripheral, SHywayA, DDR, bus, SHyway, and CPU clock domains.
- `mstp_clks[]` maps hardware gate bits from `MSTPCR0` and `MSTPCR1`.
- `lookups[]` exports clock names and per-device `fck` links.

## Control Flow
`arch_clk_init()` registers root clocks, publishes `clkdev` aliases, then adds divider clocks and `MSTP` clocks in order. Since the PLL multiplier is constant, all runtime variability comes from the divider register contents rather than mode pins.

## Dependencies
Depends on the SH clock framework macros from `<asm/clock.h>` and `<asm/freq.h>`, plus generic `clkdev` lookup support. The divider definitions are tightly coupled to `FRQMR1` bit layout.

## Integration Points
The exported aliases wire the clock tree into SH-X3 SCI, TMU, front-end, CSM, H8EX, HUDI, and DMAC consumers. The architecture layer can also expose generic names like `cpu_clk`, `bus_clk`, and `shyway_clk` for other low-level code.

## Risks
Hard-coding the PLL multiplier is simple but fragile if any SH-X3 stepping changes the PLL contract. As with the other legacy clock files, missing `clkdev` aliases would manifest only when the corresponding device probes or computes timings.

## Test/Build Signals
Build success requires the SH-X3 platform and legacy SH clock framework. Runtime validation comes from successful clock registration and sensible timer/serial operation on SH-X3 systems.
