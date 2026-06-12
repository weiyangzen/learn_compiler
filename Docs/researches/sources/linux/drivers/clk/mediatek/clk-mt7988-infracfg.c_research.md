# Research: sources/linux/drivers/clk/mediatek/clk-mt7988-infracfg.c

## Purpose
This file provides the MT7988 infracfg clock provider. It defines local UART/SPI/PWM/PCIe muxes, a large four-bank infra gate set, and a sparse reset-controller mapping.

## Important APIs and data structures
- `struct mtk_mux infra_muxes[]` contains local selectors for UART, SPI, PWM, and per-port PCIe TL clocks.
- `struct mtk_gate_regs infra0_cg_regs` through `infra3_cg_regs` describe four gate banks.
- `struct mtk_gate infra_clks[]` exports a broad peripheral fabric clock set for PWM, audio, storage, USB, and four-port PCIe infrastructure.
- `u16 infra_rst_ofs[]`, `u16 infra_idx_map[]`, and `struct mtk_clk_rst_desc infra_rst_desc` model the reset-controller layout.
- `struct mtk_clk_desc infra_desc` packages the gates, muxes, spinlock, and reset descriptor.

## Control flow
The driver uses `mtk_clk_simple_probe()`/`mtk_clk_simple_remove()` with `infra_desc` selected by the `mediatek,mt7988-infracfg` OF match. The generic helper registers the muxes and gates, publishes the provider, and registers the reset-controller data embedded in the descriptor.

## Dependencies
This file depends on the MediaTek mux, gate, and reset helper framework, Linux OF/platform support, and the MT7988 clock/reset binding headers. It relies on root clocks such as `sysaxi_sel`, `aud_l_sel`, `usb_sys_sel`, `pextp_tl_sel`, and `top_xtal`.

## Integration points
The provider feeds a large set of peripheral and transport clients, especially USB, storage, UART/SPI, audio-side infrastructure, and up to four PCIe ports. The per-port PCIe muxes are a notable integration point because they bridge top-level selectors into port-specific TL clocks. The reset descriptor exposes selected infrastructure resets to consumers.

## Risks
This is one of the densest files in the set: many nearly identical gates are repeated per port, which increases maintenance risk. The sparse reset map only covers specific IDs, so adding more reset consumers requires careful alignment with bindings. Some gates are marked critical, meaning errors here can affect basic board operation rather than only optional peripherals.

## Test and build signals
Signals include successful probe and reset-controller registration, correct resolution of port-specific PCIe and USB clocks, and functional bring-up of UART/SPI/storage/USB/PCIe clients. Multi-port PCIe validation is especially relevant because of the repeated per-port mux and gate patterns.
