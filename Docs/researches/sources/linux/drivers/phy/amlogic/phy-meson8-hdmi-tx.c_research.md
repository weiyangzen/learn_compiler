# Research: sources/linux/drivers/phy/amlogic/phy-meson8-hdmi-tx.c

## Purpose
This driver exposes the Meson8/Meson8b/Meson8m2 HDMI TX PHY through the generic PHY framework. It programs HHI HDMI PHY registers and manages the TMDS clock used by the HDMI transmitter.

## Important APIs/Data Structures
`struct phy_meson8_hdmi_tx_priv` stores the parent HHI syscon regmap and `tmds_clk`. The PHY ops are `.init`, `.exit`, `.power_on`, and `.power_off`. Important registers are `HHI_HDMI_PHY_CNTL0`, `HHI_HDMI_PHY_CNTL1`, and `HHI_HDMI_PHY_CNTL2`.

## Control Flow
Probe verifies a memory resource exists, allocates private data, gets the parent HHI regmap, gets the TMDS clock, creates the PHY, and registers `of_phy_simple_xlate`. Init prepares/enables the TMDS clock; exit disables it. Power-on selects one of two vendor-derived `HDMI_CTL0` values depending on whether the TMDS rate is at least 2.97 GHz, writes control values, then performs a three-cycle soft reset sequence with clock enabled. Power-off writes a low-power/vendor register pattern.

## Dependencies
The driver depends on generic PHY, clocks, OF, platform resources, and MFD syscon/regmap. Its control values are derived from vendor BSP behavior rather than detailed public documentation.

## Integration Points
The compatible string is `amlogic,meson8-hdmi-tx-phy`. The HDMI bridge/encoder path consumes this PHY and must provide a correct TMDS clock rate before power-on.

## Risks
The power-on sequence is magic-value driven and timing-sensitive. The probe checks for a memory resource but writes through the parent syscon, so DT shape matters. Incorrect TMDS clock rate can select the wrong tuning value.

## Test/Build Signals
Runtime signals include successful HHI syscon lookup, TMDS clock enable, HDMI link/pixel output at low and high rates, and clean power-off/on cycles.
