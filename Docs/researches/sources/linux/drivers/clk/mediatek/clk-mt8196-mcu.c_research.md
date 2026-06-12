# Research: sources/linux/drivers/clk/mediatek/clk-mt8196-mcu.c

## Purpose
Registers single-PLL providers for MT8196 CPU big-little, CCI, and PTP PLL control blocks.

## Important APIs/Data Structures
- PLL data tables describe 6 PLL entries with per-PLL register offsets, PCW metadata, and enable/reset bits consumed by `mtk_clk_register_plls()`.
- Each OF match entry points directly at one `struct mtk_pll_data` array, and the probe expects exactly one exported clock per compatible.

## Control Flow
- The custom probe allocates a `clk_hw_onecell_data` container, registers the local clocks in staged order, and only then adds the OF clock provider.
- PLL registration is explicit, with failure handling that unwinds previously registered clocks before returning the probe error.
- Remove handling is paired with `clk_mt8196_mcu_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mediatek,mt8196-clock.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-pll.h`, `clk-mtk.h`.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8196-armpll-bl-pll-ctrl`, `mediatek,mt8196-armpll-b-pll-ctrl`, `mediatek,mt8196-armpll-ll-pll-ctrl`, `mediatek,mt8196-ccipll-pll-ctrl`, `mediatek,mt8196-ptppll-pll-ctrl`.
- The runtime descriptor/PLL table is selected from match data, so DT compatibility directly controls which clock inventory is registered.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.

## Risks
- PLL descriptors are sensitive to register offsets, PCW widths, power-down bits, and enable semantics; a small metadata error can destabilize rates across many downstream clocks.
- Each compatible is expected to expose exactly one PLL; the probe hardcodes `num_plls = 1`, so the binding and array contents must stay in lockstep.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; confidence comes from building the driver and exercising probe/remove paths that allocate `clk_data`, register clocks, and install the OF provider without unwinding errors.
