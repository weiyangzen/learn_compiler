# Research: sources/linux/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8183.c

## Purpose
- Supplies MT8183-specific MIPI DSI TX PLL and signal callbacks for the common MediaTek MIPI TX driver.
- Adds calibration-data application and a newer register layout compared with MT8173.

## Important APIs/Data Structures
- `mtk_mipi_tx_pll_ops` uses `.enable` and `.disable` clock callbacks instead of prepare/unprepare.
- `mtk_mipi_tx_config_calibration_data()` writes per-lane resistance trim bits from `mipi_tx->rt_code[]`.
- `mtk_mipi_tx_power_on_signal()` and `mtk_mipi_tx_power_off_signal()` manage bandgap, lane switch control, drive voltage, calibration data, and clock-lane mode.
- `mt8183_mipitx_data` exports the MT8183 callback set.

## Control Flow
- PLL enable selects a post-divider bucket from data rate, powers SDM, releases isolation, writes PCW using a 26 MHz reference, updates POSDIV, and enables the PLL.
- PLL disable clears PLL enable, isolates SDM, and powers it down.
- Determine-rate clamps the requested rate to 125 MHz through 1.6 GHz.
- Signal power-on enables bandgap core/LPF, clears software lane control bits, maps requested drive strength to `RG_DSI_HSTX_LDO_REF_SEL`, writes calibration bits, and enables clock-lane clock mode.
- Signal power-off enables software lane control bits and shuts bandgap state down to pad-tie selection.

## Dependencies
- Depends on the common MIPI DSI header, MediaTek I/O helpers, and calibration data collected by the common probe from NVMEM.

## Integration Points
- Common MIPI TX probe selects `mt8183_mipitx_data` for `mediatek,mt8183-mipi-tx`.
- The common power-on path enables the PLL clock and then calls these signal callbacks.

## Risks
- PCW calculation assumes a 26 MHz reference.
- Calibration data of zero is replaced with defaults, but malformed NVMEM data is only logged by the common reader.
- Unsupported data rates return `-EINVAL` during PLL enable.

## Test/Build Signals
- Build signal is composite MIPI DSI driver linking with `mt8183_mipitx_data`.
- Runtime validation is DSI clock enable/disable, calibrated lane settings, and panel operation on MT8183.
