# Research: sources/linux/drivers/phy/mediatek/phy-mtk-hdmi-mt2701.c

## Purpose
- Supplies MT2701-specific HDMI PHY PLL and TMDS callbacks for the common MediaTek HDMI PHY driver.
- Programs HTPLL, bias, serializer, pre-driver, and driver enable sequences.

## Important APIs/Data Structures
- `mtk_hdmi_phy_pll_ops` provides clock prepare, unprepare, set-rate, determine-rate, and recalc-rate callbacks.
- `mtk_hdmi_phy_enable_tmds()` and `mtk_hdmi_phy_disable_tmds()` control the TMDS analog path.
- `mtk_hdmi_phy_2701_conf` exports the callback table used by the common HDMI probe.

## Control Flow
- PLL prepare enables autok, disables RLH, sets post-divider, enables bias, PLL, clock LDO, SLDO, serializer, pre-driver, and driver with required sleeps.
- PLL set-rate selects a TX post-divider from the requested rate, programs fixed PLL feedback/divider/current fields, and applies impedance and bias defaults.
- Recalc-rate derives the output from predivider, feedback divider, TX post-divider, and TX position divider enable state.
- TMDS enable follows the same analog bring-up sequence; disable reverses it.

## Dependencies
- Depends on `phy-mtk-hdmi.h` for shared structures and `phy-mtk-io.h` for register field helpers.
- Linked into `phy-mtk-hdmi-drv` by the MediaTek Makefile.

## Integration Points
- The common HDMI driver selects `mtk_hdmi_phy_2701_conf` for `mediatek,mt2701-hdmi-phy`.
- The registered PHY PLL clock uses these `clk_ops`.

## Risks
- `determine_rate()` does not adjust the requested rate.
- Many rate settings are fixed constants, so unsupported pixel-clock combinations may rely on broader HDMI stack constraints.
- Bring-up and shutdown ordering is encoded as register writes with fixed sleeps.

## Test/Build Signals
- Successful link of `phy-mtk-hdmi-drv` confirms the exported config is present.
- Runtime signals include PLL clock registration, rate recalculation, and HDMI output on MT2701 hardware.
