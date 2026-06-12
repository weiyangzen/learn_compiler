# Research: sources/linux/drivers/phy/samsung/phy-exynos-dp-video.c

## Purpose
This file provides a small generic PHY driver for Exynos DisplayPort video PHY power isolation control. It supports Exynos5250 and Exynos5420 PMU register offsets.

## Important APIs and Data Structures
`struct exynos_dp_video_phy_drvdata` carries the PMU control offset. `struct exynos_dp_video_phy` stores the PMU regmap and selected drvdata. The PHY operations are `exynos_dp_video_phy_power_on()` and `exynos_dp_video_phy_power_off()`, which set or clear `EXYNOS4_PHY_ENABLE`.

## Control Flow
Probe allocates state, resolves the PMU regmap from the parent syscon or `samsung,pmu-syscon`, selects match data, creates a single generic PHY, attaches state with `phy_set_drvdata()`, and registers `of_phy_simple_xlate`. Power-on disables isolation by setting the enable bit; power-off enables isolation by clearing it.

## Dependencies
The driver depends on OF matching, generic PHY, regmap/syscon, and PMU register definitions from Exynos PMU headers.

## Integration Points
Device tree compatibles `samsung,exynos5250-dp-video-phy` and `samsung,exynos5420-dp-video-phy` select the correct PMU control offset. DisplayPort controller drivers consume the provided PHY through the generic PHY framework.

## Risks
The driver assumes the PMU regmap is available through either parent syscon compatibility or a legacy phandle. A wrong PMU offset would invert or miss DP PHY isolation control, causing DP link bring-up failure.

## Test and Build Signals
Build signals come from `CONFIG_PHY_EXYNOS_DP_VIDEO`. Runtime signals are successful probe, no PMU lookup error, and DisplayPort operation across power-on/power-off cycles.
