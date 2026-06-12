# Research: sources/linux/drivers/clk/mediatek/clk-mt8195-apusys_pll.c

## Purpose
- This file implements the MediaTek APU-local PLL provider for the SoC-specific block described by `clk-mt8195-apusys_pll.c`.
- Its main job is to describe PLL or PLL-with-FHCTL state so the Common Clock Framework can expose root clocks with SoC-specific register layouts.

## Important APIs/Data Structures
- It describes `4` PLL entries through `struct mtk_pll_data` records.
- `apusys_plls` declares 4 PLL descriptions with SoC-specific register offsets and tuning metadata.

## Control Flow
- `clk_mt8195_apusys_pll_probe()` allocates onecell clock storage, registers the local PLL table with `mtk_clk_register_plls()`, and only then publishes the provider with `of_clk_add_hw_provider()`.
- `clk_mt8195_apusys_pll_remove()` removes the provider, unregisters the PLLs, and frees the onecell storage.
- Runtime selection is driven by a single compatible match and `0` descriptor object for this hardware block.
- After successful registration, the driver exposes a `clk_hw_onecell_data` provider so downstream consumers can resolve the IDs declared in the dt-binding header.
- Driver-private teardown state is stored in platform driver data, which is then used during remove-time unregistration.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8195-clk.h`.
- Relies on common MediaTek clock helpers from `clk-mtk.h`, `clk-pll.h`.
- Hooks into generic kernel frameworks through `linux/clk-provider.h`, `linux/platform_device.h`.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8195-apusys_pll`.
- These PLLs integrate with the APU clock tree and are consumed indirectly by later mux or gate providers rather than by ordinary peripherals alone.

## Risks
- The largest maintenance risk is table drift: a wrong gate bit, parent name, compatible string, or reset offset compiles cleanly but can leave the hardware block ungated, unclocked, or mismatched to device tree.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by successful clock-provider registration through `of_clk_add_hw_provider()` and clean unwind behavior on any intermediate registration failure.
