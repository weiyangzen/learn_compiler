# Research: sources/linux/drivers/phy/mediatek/phy-mtk-mipi-dsi.c

## Purpose
- Implements the common MediaTek MIPI DSI TX PHY driver.
- Registers a SoC-specific MIPI TX PLL clock and exposes power control through the generic PHY framework.

## Important APIs/Data Structures
- `mtk_mipi_tx_from_clk_hw()` converts a clock hardware pointer to `struct mtk_mipi_tx`.
- `mtk_mipi_tx_pll_set_rate()` and `mtk_mipi_tx_pll_recalc_rate()` maintain cached data rate for SoC-specific PLL ops.
- `mtk_mipi_tx_ops` provides PHY `.power_on` and `.power_off`.
- `mtk_mipi_tx_get_calibration_datal()` reads optional NVMEM calibration data into five `rt_code` entries.
- `mtk_mipi_tx_match[]` maps MT2701, MT8173, and MT8183 compatibles to SoC data.

## Control Flow
- Probe selects SoC driver data, maps MMIO, obtains the reference clock, reads and clamps `drive-strength-microamp`, reads `clock-output-names`, registers the PLL `clk_hw`, creates a PHY, registers a PHY provider, reads optional calibration data, and registers an OF clock provider.
- Power-on prepares/enables the registered PLL clock and then calls the SoC-specific signal enable callback.
- Power-off calls the SoC-specific signal disable callback and disables/unprepares the PLL clock.
- Calibration reading tolerates missing or invalid NVMEM cells and logs informational messages.

## Dependencies
- Depends on generic PHY, common clock provider APIs, NVMEM consumer APIs, OF/device properties, and SoC-specific data objects from sibling files.

## Integration Points
- DSI host/display drivers consume both the PHY and the exported PLL clock.
- SoC-specific files provide PLL ops and signal callbacks through `struct mtk_mipitx_data`.

## Risks
- Required `clock-output-names` and reference clock are probe-fatal.
- The function name `mtk_mipi_tx_get_calibration_datal` appears misspelled but is internally consistent.
- Optional calibration failures are ignored, which is deliberate but can hide analog margin issues.

## Test/Build Signals
- Build signal is successful link of `phy-mtk-mipi-dsi-drv`.
- Runtime signals include PLL clock registration, PHY provider registration, and DSI panel link operation.
