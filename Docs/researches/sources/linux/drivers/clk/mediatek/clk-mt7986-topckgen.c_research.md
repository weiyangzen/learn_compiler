# Research: sources/linux/drivers/clk/mediatek/clk-mt7986-topckgen.c

## Purpose
This file is the MT7986 top clock generator. It builds the SoC root clock graph using fixed clocks, fixed factors, and a large mux tree with several critical clocks.

## Important APIs and data structures
- `struct mtk_fixed_clk top_fixed_clks[]` declares the 40 MHz XTAL and 50 MHz JTAG fixed roots.
- `struct mtk_fixed_factor top_divs[]` derives the clock fanout from PLL outputs.
- Numerous `__initconst` parent arrays define source choices for storage, SPI, UART, PWM, DRAMC, system bus, networking, audio, USB, and PHY paths.
- `struct mtk_mux top_muxes[]` encodes the top-level mux tree and its update registers.
- `struct mtk_clk_desc topck_desc` packages fixed clocks, factors, muxes, and the shared spinlock.

## Control flow
The driver uses `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()` with `topck_desc` supplied by the `mediatek,mt7986-topckgen` OF match. The common helper registers the fixed roots, factors, and muxes, then publishes the provider.

## Dependencies
Dependencies include the MediaTek common mux/clock framework, Linux platform-driver support, and the MT7986 clock binding header. The file depends on PLL names supplied by the MT7986 apmixed provider and exports parent names consumed by MT7986 infracfg and Ethernet files.

## Integration points
This file is the main parent-name source for downstream MT7986 drivers. Clocks such as `sysaxi_sel`, `netsys_mcu_sel`, `sgm_325m_sel`, `u2u3_sys_sel`, `aud_l_sel`, and `pextp_tl_ck_sel` are referenced later by infra and networking providers.

## Risks
The mux table includes critical clocks for DRAMC and the main interconnect, so mistakes can hang the system rather than merely disabling one peripheral. Because the file uses generic descriptor-based probing, semantic errors in mux fields may only be caught by runtime behavior. The dense update-register programming in `MUX_GATE_CLR_SET_UPD*` definitions raises the cost of manual maintenance.

## Test and build signals
Signals include successful simple-probe registration, correct publication of critical clocks, and successful resolution of top-level parent names by downstream providers. Runtime checks across storage, networking, USB, and basic peripheral functionality provide broad coverage.
