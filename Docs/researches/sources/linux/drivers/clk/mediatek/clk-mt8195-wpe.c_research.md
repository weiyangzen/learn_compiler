# Research: sources/linux/drivers/clk/mediatek/clk-mt8195-wpe.c

## Purpose
Defines MT8195 WPE and WPE VPP companion gate clocks, splitting the warp engine and two VPP-facing subdomains by compatible.

## Important APIs/Data Structures
- `struct mtk_gate_regs` tables `wpe_cg_regs, wpe_vpp0_cg_regs, wpe_vpp1_cg_regs` describe the set/clear/status register banks that back the exported gates.
- Gate arrays such as `wpe_clks` encode 59 gate definitions, mostly through `GATE_MTK`-style macros that bind clock IDs, parent names, shifts, and gate ops.
- Clock publication is grouped through descriptor objects `wpe_desc, wpe_vpp0_desc, wpe_vpp1_desc` that are passed to the common MediaTek probe helpers or selected through OF match data.

## Control Flow
- The file is declarative: static tables are built at compile time and the runtime path is mostly delegated to `mtk_clk_simple_probe`, which consumes `OF match data` and publishes the descriptor without custom per-clock logic.
- Remove handling is paired with `mtk_clk_simple_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mt8195-clk.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-gate.h`, `clk-mtk.h`.
- Parent clock names referenced in this file include `top_wpe_vpp`, `top_img`; they must be provided by other MTK clock drivers before consumers can resolve the full tree.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8195-wpesys`, `mediatek,mt8195-wpesys_vpp0`, `mediatek,mt8195-wpesys_vpp1`.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.
- The runtime descriptor/PLL table is selected from match data, so DT compatibility directly controls which clock inventory is registered.

## Risks
- The gate tables are pure register metadata, so wrong bit positions, parent names, or register-bank selection would compile cleanly but break runtime clock enable sequencing.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; the main build signal is successful compilation against the MediaTek clock framework and successful probe-time registration through the shared helper path.
