# Research: sources/linux/drivers/clk/mediatek/clk-mt8365.c

## Purpose
Defines the main MT8365 topckgen, infracfg, pericfg, and mcucfg clock trees in one driver.

## Important APIs/Data Structures
- `struct mtk_gate_regs` tables `top0_cg_regs, top1_cg_regs, top2_cg_regs, ifr2_cg_regs` describe the set/clear/status register banks that back the exported gates.
- Gate arrays such as `top_clk_gates` encode 109 gate definitions, mostly through `GATE_MTK`-style macros that bind clock IDs, parent names, shifts, and gate ops.
- The file declares 61 fixed-clock or fixed-factor roots that become parent candidates for later muxes and gates.
- Mux/composite tables contribute 14 mux-style selectors that encode parent arrays and register bitfields for top-level clock source selection.
- Divider/composite divider entries contribute 10 programmable divider outputs, primarily for audio or top-clock fanout paths.
- Clock publication is grouped through descriptor objects `topck_desc, infra_desc, peri_desc, mcu_desc` that are passed to the common MediaTek probe helpers or selected through OF match data.

## Control Flow
- The file is declarative: static tables are built at compile time and the runtime path is mostly delegated to `mtk_clk_simple_probe`, which consumes `OF match data` and publishes the descriptor without custom per-clock logic.
- Remove handling is paired with `mtk_clk_simple_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mediatek,mt8365-clk.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-gate.h`, `clk-mux.h`, `clk-mtk.h`.
- Parent clock names referenced in this file include `clk32k`, `clk26m`, `usb20_192m_d4`, `lvdstx_dig_cts`, `vpll_dpix`, `apll12_ck_div0`, `apll12_ck_div1`, `apll12_ck_div2`; they must be provided by other MTK clock drivers before consumers can resolve the full tree.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8365-topckgen`, `mediatek,mt8365-infracfg`, `mediatek,mt8365-pericfg`, `mediatek,mt8365-mcucfg`.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.

## Risks
- The gate tables are pure register metadata, so wrong bit positions, parent names, or register-bank selection would compile cleanly but break runtime clock enable sequencing.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; the main build signal is successful compilation against the MediaTek clock framework and successful probe-time registration through the shared helper path.
