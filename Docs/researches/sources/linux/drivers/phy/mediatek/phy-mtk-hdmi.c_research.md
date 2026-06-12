# Research: sources/linux/drivers/phy/mediatek/phy-mtk-hdmi.c

## Purpose
- Implements the common MediaTek HDMI PHY platform driver.
- Registers the SoC-specific HDMI PHY as both a generic PHY and a PLL clock provider, with optional regulator support.

## Important APIs/Data Structures
- `mtk_hdmi_phy_dev_ops` wraps generic PHY `.power_on`, `.power_off`, and `.configure`.
- `to_mtk_hdmi_phy()` converts a `clk_hw` back to the containing HDMI PHY state.
- `struct mtk_hdmi_phy` and `struct mtk_hdmi_phy_conf` are defined in the shared header and populated here.
- `mtk_hdmi_phy_match[]` maps MT2701, MT8173, and MT8195 compatibles to SoC-specific configs.

## Control Flow
- Probe maps registers, obtains `pll_ref`, reads `clock-output-names`, selects match data, registers the PLL clock, reads `mediatek,ibias` and `mediatek,ibias_up`, creates a generic PHY, registers a PHY provider, optionally powers down TMDS by default, optionally registers an HDMI regulator, and registers an OF clock provider.
- Power-on enables the registered PLL clock and then calls the SoC-specific TMDS enable callback.
- Power-off calls the SoC-specific TMDS disable callback and disables the PLL clock.
- Configure delegates to a SoC-specific callback when one exists.

## Dependencies
- Depends on generic PHY, common clock, regulator framework, OF clock provider registration, and SoC-specific config objects linked from sibling files.
- Requires DT properties `clock-output-names`, `mediatek,ibias`, and `mediatek,ibias_up`.

## Integration Points
- HDMI controller consumers use the generic PHY provider and the PLL clock exported by this driver.
- MT8195 can expose an additional regulator described by its config.

## Risks
- Missing config callbacks prevent PHY ops creation.
- Required DT properties are hard failures during probe.
- Default impedance values are hard-coded unless future code adds configuration.

## Test/Build Signals
- Build signal is successful composite object linking against all extern configs.
- Runtime validation includes PLL clock provider registration, PHY provider registration, and HDMI modesetting through power/configure callbacks.
