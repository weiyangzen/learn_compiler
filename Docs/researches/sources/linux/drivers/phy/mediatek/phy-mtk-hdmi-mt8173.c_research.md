# Research: sources/linux/drivers/phy/mediatek/phy-mtk-hdmi-mt8173.c

## Purpose
- Provides MT8173-specific HDMI PHY PLL and TMDS callbacks for the shared MediaTek HDMI PHY driver.
- Handles rate-dependent parent-rate selection, PLL programming, output bias, and impedance tuning.

## Important APIs/Data Structures
- `mtk_hdmi_phy_pll_ops` defines MT8173 clock operations.
- `mtk_hdmi_phy_8173_conf` exports flags and callbacks to the common HDMI driver.
- Register macros cover PLL fields, TX divider, serializer/pre-driver/driver enables, and per-channel bias/impedance.

## Control Flow
- PLL prepare enables autok, postdivider, PLL bias, PLL core, LPF, and TX divider.
- Determine-rate stores the requested PLL rate and asks for parent rate equal to the requested rate below or at 74.25 MHz, otherwise half rate.
- Set-rate chooses pre-divider and divider buckets, programs PLL feedback/current fields, then chooses lower or higher bias/impedance settings based on whether the rate is below 165 MHz.
- TMDS enable sets serializer, pre-driver, and driver bits; disable clears them.

## Dependencies
- Depends on the shared HDMI header and MediaTek PHY I/O helpers.
- Uses common clock framework callback contracts and is linked into the HDMI composite object.

## Integration Points
- Selected by the common HDMI match entry for `mediatek,mt8173-hdmi-phy`.
- Uses `ibias`, `ibias_up`, and driver impedance fields populated by the common probe.

## Risks
- Recalc returns the cached `pll_rate`, so it depends on determine/set-rate flow having run.
- Rate buckets are coarse and may not validate every HDMI mode independently.
- Incorrect DT `mediatek,ibias` or `mediatek,ibias_up` values directly affect analog drive.

## Test/Build Signals
- Build signal is successful composite HDMI link with `mtk_hdmi_phy_8173_conf`.
- Runtime validation is HDMI PLL rate changes and stable TMDS output on MT8173.
