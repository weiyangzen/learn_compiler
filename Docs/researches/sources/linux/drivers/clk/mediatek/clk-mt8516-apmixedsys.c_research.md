# Research: sources/linux/drivers/clk/mediatek/clk-mt8516-apmixedsys.c

## Purpose
Registers the MT8516 analog PLL provider for the SoC APMIXEDSYS block.

## Important APIs/Data Structures
- PLL data tables describe 9 PLL entries with per-PLL register offsets, PCW metadata, and enable/reset bits consumed by `mtk_clk_register_plls()`.

## Control Flow
- The custom probe allocates a `clk_hw_onecell_data` container, registers the local clocks in staged order, and only then adds the OF clock provider.
- PLL registration is explicit, with failure handling that unwinds previously registered clocks before returning the probe error.
- Remove handling is implicit because the driver relies on built-in lifetime and only needs manual PLL unregistration on probe failure.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mt8516-clk.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-pll.h`, `clk-mtk.h`.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8516-apmixedsys`.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.

## Risks
- PLL descriptors are sensitive to register offsets, PCW widths, power-down bits, and enable semantics; a small metadata error can destabilize rates across many downstream clocks.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- There are no file-local tests; confidence comes from building the driver and exercising probe paths that allocate `clk_data`, register clocks, and install the OF provider without unwinding errors.
- The file uses `builtin_platform_driver`, so it is expected to be built into the kernel image rather than loaded as a module in typical configurations.
