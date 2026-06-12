# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_hdmi_phy_clk.c

## Purpose
This file registers the HDMI PHY PLL-derived clock used by H3/A64/R40-style HDMI PHY variants. It selects one or two PLL parents and programs the PHY PLL predivider.

## Important APIs/Data Structures
- `struct sun8i_phy_clk` wraps `clk_hw` and a `struct sun8i_hdmi_phy` pointer.
- `sun8i_phy_clk_create()` registers `hdmi-phy-clk` with one or two parents.
- Clock ops implement determine-rate, recalc-rate, set-rate, get-parent, and set-parent.
- Divider programming uses `SUN8I_HDMI_PHY_PLL_CFG2_PREDIV*`; parent selection uses `SUN8I_HDMI_PHY_PLL_CFG1_CKIN_SEL*`.

## Control Flow
The PHY init path calls `sun8i_phy_clk_create()` when a variant advertises `has_phy_clk`. Clock rate determination searches all parents and divisors 1-16, preferring an exact or closest non-overflow result. Set-rate writes the best predivider, while parent ops update the PLL input select bit.

## Dependencies
The file depends on Linux `clk-provider` and shared HDMI PHY register/state definitions from `sun8i_dw_hdmi.h`.

## Integration Points
`sun8i_hdmi_phy_init()` creates and enables this clock, and H3-family PHY mode configuration calls `clk_set_rate(phy->clk_phy, pixel_clock)` before programming analog/PLL state.

## Risks
The clock provider and PHY configuration both write PLL CFG registers, so masks must preserve unrelated fields. Set-rate selects only dividers that do not exceed the requested rate, which may undershoot when no exact divisor exists. Parent index validation only permits the optional two-parent model.

## Test/Build Signals
Build signal is successful clock-provider linkage. Runtime signals include `hdmi-phy-clk` registration, correct parent selection for R40 second-PLL cases, and visible HDMI output at common pixel clocks.
