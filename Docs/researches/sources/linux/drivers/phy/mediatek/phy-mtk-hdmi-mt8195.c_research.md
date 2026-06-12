# Research: sources/linux/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.c

## Purpose
- Implements MT8195-specific HDMI PHY clock, TMDS, HDMI 2.0 clock-ratio, and 5 V regulator control callbacks.
- Calculates fractional PLL programming for 25 MHz to 594 MHz pixel clocks.

## Important APIs/Data Structures
- `mtk_hdmi_pll_calc()` derives TX post-divider, predivider, feedback divider, and digital divider values from the requested rate.
- `mtk_hdmi_pll_set_hw()` writes the calculated PLL fields and digital divider registers.
- `mtk_hdmi_pll_drv_setting()` selects bias and impedance based on TMDS/pixel clock ranges.
- `mtk_hdmi_pwr5v_regulator_ops` and `mtk_hdmi_phy_pwr5v_desc` expose an HDMI 5 V regulator backed by a register bit.
- `mtk_hdmi_phy_8195_conf` exports the MT8195 configuration to the common HDMI driver.

## Control Flow
- Set-rate stores the requested PLL rate through determine-rate, then calls the PLL calculator and hardware writer.
- PLL prepare enables TX position divider, serializer/driver output paths, disables FRL lane bits, applies drive settings, powers bandgap/LDOs, powers the PLL, releases isolation, and clears PLL powerdown.
- Configure sets the PLL rate from `opts->dp.link_rate` and then applies the HDMI 2.0 TMDS clock ratio based on whether the rate exceeds 340 MHz.
- TMDS enable/disable toggles driver enable bits; regulator callbacks toggle `RG_HDMITX_PWR5V_O`.

## Dependencies
- Uses shared HDMI structures, MT8195 register definitions, MediaTek I/O helpers, common clock framework, regulator framework, and unit constants.
- Linked into the HDMI composite driver and selected for `mediatek,mt8195-hdmi-phy`.

## Integration Points
- Common HDMI probe registers the PLL clock and optional regulator using this configuration.
- HDMI controller configuration reaches this file through the generic PHY `.configure` callback and common wrapper.

## Risks
- PLL calculation rejects rates outside 25 MHz to 594 MHz and invalid divider combinations.
- Configure uses `phy_configure_opts_dp` fields for HDMI-specific rate programming, so caller conventions must match.
- Drive-strength comments and threshold logic encode analog assumptions that need hardware validation.

## Test/Build Signals
- Build signal is successful link of the HDMI composite object with the MT8195 config and regulator descriptor.
- Runtime signals include successful `clk_set_rate()`, correct 1:10 versus 1:40 TMDS clock ratio, regulator toggling, and HDMI output.
