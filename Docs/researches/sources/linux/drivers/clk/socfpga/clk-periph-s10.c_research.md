# Research: sources/linux/drivers/clk/socfpga/clk-periph-s10.c

## Purpose
This file provides the shared peripheral-clock constructors for Stratix10, Agilex, N5X, and Agilex5 families. It covers PLL counter outputs, counted free clocks, and bypass-aware intermediate clocks.

## Important APIs/Data Structures
- `n5x_clk_peri_c_clk_recalc_rate()`, `clk_peri_c_clk_recalc_rate()`, and `clk_peri_cnt_clk_recalc_rate()` implement the different divider schemes used across families.
- `clk_periclk_get_parent()` resolves parent source either from a bypass register or from the standard free-clock source field.
- `s10_register_periph()`, `n5x_register_periph()`, `s10_register_cnt_periph()`, and `agilex5_register_cnt_periph()` are the descriptor-driven constructors.
- `struct socfpga_periph_clk` instances store the live MMIO pointers and optional bypass metadata.

## Control Flow
Each constructor allocates a peripheral clock object, translates descriptor offsets into register pointers, fills the appropriate `clk_init_data`, and registers the CCF clock. Which recalc function is used depends on the descriptor family: N5X uses bit-sliced counter fields, standard S10/Agilex PLL counters use a low-bitfield divide, and counted/bypass-aware clocks use either fixed divisors or local register values.

During runtime parent resolution, the code checks bypass state first, returning the bypassed parent when active, then falls back to the standard free-source bits in the clock register. Top-level platform drivers call these constructors in dependency order to build the complete tree.

## Dependencies
- Shared SoCFPGA descriptor headers `stratix10-clk.h` and `clk.h`.
- Linux CCF and MMIO infrastructure.

## Integration Points
- Used directly by `clk-agilex.c`, `clk-agilex5.c`, and the Stratix10 top-level driver.
- Bridges the high-level descriptor tables in those files to concrete registered `clk_hw` instances.

## Risks
- The file multiplexes several hardware generations in one implementation, so formula or field-layout assumptions are easy to cross-wire.
- Bypass handling changes the parent identity reported to CCF, which affects consumer-visible topology and rate propagation.
- Some rate formulas assume divisors are never zero; descriptor or firmware errors could make bad register contents hazardous.

## Test/Build Signals
- Callers log per-clock constructor failures.
- Runtime coverage comes from correct derived rates of PLL counters, free clocks, and interconnect clocks across S10/Agilex-class platforms.
