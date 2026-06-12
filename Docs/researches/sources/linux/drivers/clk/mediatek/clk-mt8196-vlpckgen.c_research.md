# Research: sources/linux/drivers/clk/mediatek/clk-mt8196-vlpckgen.c

## Purpose
Builds the MT8196 very-low-power clock generator, combining fixed factors, muxes, PLLs, and APLL tuner initialization.

## Important APIs/Data Structures
- PLL data tables describe 3 PLL entries with per-PLL register offsets, PCW metadata, and enable/reset bits consumed by `mtk_clk_register_plls()`.
- The file declares 5 fixed-clock or fixed-factor roots that become parent candidates for later muxes and gates.
- Mux/composite tables contribute 25 mux-style selectors that encode parent arrays and register bitfields for top-level clock source selection.
- A local `regmap_config` is used so the probe can both register clocks and perform direct tuner initialization through regmap writes.

## Control Flow
- The custom probe allocates a `clk_hw_onecell_data` container, registers the local clocks in staged order, and only then adds the OF clock provider.
- PLL registration is explicit, with failure handling that unwinds previously registered clocks before returning the probe error.
- Registration order matters: fixed factors are registered before muxes, and muxes before PLL-backed or provider-facing outputs so parent relationships are valid when the provider goes live.
- After the provider is installed, the probe writes tuner defaults into the VLP APLL tuner registers, so software initialization extends beyond simple clock object registration.
- Remove handling is paired with `clk_mt8196_vlp_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mediatek,mt8196-clock.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-pll.h`, `clk-mux.h`, `clk-mtk.h`.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8196-vlpckgen`.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.

## Risks
- PLL descriptors are sensitive to register offsets, PCW widths, power-down bits, and enable semantics; a small metadata error can destabilize rates across many downstream clocks.
- The probe uses a function-local static MMIO base and programs tuner registers directly, so ordering and multi-instance assumptions are implicit rather than enforced in this file.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; confidence comes from building the driver and exercising probe/remove paths that allocate `clk_data`, register clocks, and install the OF provider without unwinding errors.
