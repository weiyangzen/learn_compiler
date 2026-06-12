# Research: sources/linux/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8173.c

## Purpose
- Provides MT2701 and MT8173 MIPI DSI TX PLL and lane-signal callbacks for the common MediaTek MIPI TX driver.
- Programs MPPLL dividers, PCW, bandgap, LDOs, and lane LDO output state.

## Important APIs/Data Structures
- `mtk_mipi_tx_pll_ops` implements PLL prepare/unprepare/determine-rate/set-rate/recalc-rate for this register layout.
- `mtk_mipi_tx_power_on_signal()` and `mtk_mipi_tx_power_off_signal()` toggle lane LDO outputs and pad tie-low.
- `mt2701_mipitx_data` and `mt8173_mipitx_data` export SoC-specific preserve values with shared callbacks.

## Control Flow
- PLL prepare selects divider buckets from `data_rate`, enables bandgap/core supplies, powers PLL SDM, clears PLL enable, writes dividers and fractional PCW, enables SDM fractional mode and PLL, disables SSC, and writes the preserve field.
- PLL unprepare disables the PLL, clears preserve, isolates/powers down SDM, disables bias/LDOs/bandgap, and clears divider fields.
- Determine-rate clamps the requested data rate to 50 MHz through 1.25 GHz.
- Signal power-on enables LDO output on clock and four data lanes and clears pad tie-low; signal power-off reverses that ordering.

## Dependencies
- Depends on `phy-mtk-mipi-dsi.h` shared state and `phy-mtk-io.h` register helpers.
- Linked into the MIPI DSI composite object.

## Integration Points
- Common MIPI TX probe selects `mt2701_mipitx_data` or `mt8173_mipitx_data` from compatible strings.
- The common driver calls these callbacks through `struct mtk_mipitx_data`.

## Risks
- Data rates below 50 MHz return `-EINVAL` from prepare despite determine-rate clamping normal requests.
- The PCW calculation assumes a 26 MHz reference clock.
- Lane register range assumes contiguous clock/data lane offsets.

## Test/Build Signals
- Build signal is successful link of `phy-mtk-mipi-dsi-drv`.
- Runtime validation is DSI PLL rate programming and panel link bring-up on MT2701/MT8173.
