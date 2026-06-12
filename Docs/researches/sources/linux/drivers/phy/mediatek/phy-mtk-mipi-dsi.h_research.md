# Research: sources/linux/drivers/phy/mediatek/phy-mtk-mipi-dsi.h

## Purpose
- Declares shared structures and helper prototypes for the MediaTek MIPI DSI TX composite driver.
- Defines the interface between common probe/power code and SoC-specific PLL/signal implementations.

## Important APIs/Data Structures
- `struct mtk_mipitx_data` stores a preserve value, SoC-specific clock ops, and signal enable/disable callbacks.
- `struct mtk_mipi_tx` stores device, MMIO registers, cached data rate, drive strength, five calibration codes, selected driver data, and PLL `clk_hw`.
- Shared helpers include `mtk_mipi_tx_from_clk_hw()`, `mtk_mipi_tx_pll_set_rate()`, and `mtk_mipi_tx_pll_recalc_rate()`.
- Extern declarations expose MT2701, MT8173, and MT8183 data objects.

## Control Flow
- The header has no executable control flow.
- It defines callback and state flow used when the common driver registers a clock and generic PHY, then dispatches to SoC-specific code.

## Dependencies
- Includes common clock, delay, module, NVMEM, platform, generic PHY, and slab headers needed by common and SoC-specific files.

## Integration Points
- Included by the common DSI driver and both SoC-specific implementation files.
- The Makefile composite object must include files that define all extern data symbols.

## Risks
- Structure changes affect all DSI PHY implementations.
- Callback pointers must be valid for matched SoC data; the common driver assumes them once match data is present.

## Test/Build Signals
- Build signal is successful compilation and linking of the MIPI DSI composite object.
- Runtime validation is correct callback dispatch for each supported compatible.
