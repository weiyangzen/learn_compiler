# Research: sources/linux/drivers/clk/mediatek/clk-mt7981-topckgen.c

## Purpose
This file is the MT7981 top clock generator driver. It builds the main root clock graph from PLLs into fixed factors and functional muxes used across the SoC.

## Important APIs and data structures
- `struct mtk_fixed_factor top_divs[]` derives the large root fanout from `clkxtal` and the apmixed PLLs.
- Many `__initconst` parent arrays describe selectable sources for NFI, SPI, UART, PWM, I2C, eMMC, DRAMC, system bus, networking, audio, and USB-related clocks.
- `struct mtk_mux top_muxes[]` encodes the top register-backed mux tree, including critical clocks.
- `struct mtk_clk_desc topck_desc` packages factors, muxes, and a spinlock.

## Control flow
The driver uses `mtk_clk_simple_probe()`/`mtk_clk_simple_remove()` with `topck_desc` selected by the `mediatek,mt7981-topckgen` compatible. The common helper registers the factor clocks and muxes, then publishes the provider.

## Dependencies
This file depends on the common MediaTek mux/clock helper layer, Linux platform-driver support, and the MT7981 clock binding header. It consumes PLL names from the MT7981 apmixed provider and exports names that the infracfg and Ethernet providers later depend on.

## Integration points
It is the primary parent-name source for MT7981 downstream providers. Clocks such as `sysaxi`, `uart_sel`, `i2c_sel`, `netsys_2x`, `sgm_325m`, `a1sys`, and `u2u3_sys` are created here and referenced elsewhere in the MT7981 clock subsystem.

## Risks
This file is a dense mux tree with many frequency-derived parents and several critical clocks. Parent-name consistency is the main risk because downstream providers are entirely string-linked to these names. Since probe is generic, incorrect mux semantics may not be visible until a specific peripheral switches parent at runtime.

## Test and build signals
Signals include successful simple-probe registration, correct publication of critical clocks, and downstream MT7981 drivers resolving the parent names they expect. Practical runtime coverage comes from network, storage, USB, and peripheral blocks that all depend on this root mux tree.
