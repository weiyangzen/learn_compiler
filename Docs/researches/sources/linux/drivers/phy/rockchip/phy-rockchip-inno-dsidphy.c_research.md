# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-inno-dsidphy.c

## Purpose

This driver controls Rockchip Innosilicon video combo PHYs used for MIPI DSI, LVDS, and TTL-capable hardware, with implemented generic PHY modes for MIPI D-PHY and LVDS. It programs PLL dividers, lane timing, analog power, digital resets, and mode-specific lane enables.

## Important APIs/Data Structures

`struct inno_dsidphy` stores device resources, reference and APB clocks, platform timing data, PHY and optional host MMIO bases, reset control, current `phy_mode`, validated MIPI D-PHY options, and cached PLL settings. `struct inno_video_phy_plat_data` selects the timing table, maximum rate class, and maximum lanes. `struct inno_mipi_dphy_timing` provides rate-indexed LPX, HS prepare, HS zero, and HS trail values.

`inno_dsidphy_ops` exposes `.set_mode`, `.configure`, `.power_on`, and `.power_off`. `phy_update_bits()` writes PHY subregisters addressed by register part and second address. `inno_dsidphy_pll_calc_rate()` searches valid pre-divider and feedback-divider combinations.

## Control Flow

Probe allocates state, selects platform data from compatible, maps the PHY resource, gets `ref` and `pclk` clocks, gets the `apb` reset, creates one PHY, registers a simple OF provider, and enables runtime PM.

`set_mode()` accepts `PHY_MODE_MIPI_DPHY` or `PHY_MODE_LVDS`. `configure()` is valid only in MIPI mode and stores a validated `phy_configure_opts_mipi_dphy`. `power_on()` enables clocks and runtime PM, powers bandgap/work logic, then dispatches to MIPI or LVDS programming. MIPI mode calculates PLL rate, writes prediv/fbdiv and variant-specific signal settings, resets analog/digital logic, derives timing counters from D-PHY config and timing tables, writes per-lane timing registers, and enables clock/data lanes. LVDS mode uses fixed PLL values, selects LVDS mode, powers PLL/bandgap, resets/enables LVDS digital logic, and enables LVDS analog lanes. `power_off()` disables MIPI and LVDS lanes, powers down PLL/LDO/bandgap, drops runtime PM, and disables clocks.

## Dependencies

The file depends on generic PHY, MIPI D-PHY helpers, platform device, OF, clocks, runtime PM, reset control, MMIO access, delay helpers, and bit operations. It supports compatible strings for PX30, RK3128, RK3368, RK3506, RK3568, and RV1126 DSI PHY variants.

## Integration Points

Display drivers consume the PHY via generic PHY. DSI users must set MIPI mode and configure D-PHY options before power-on. LVDS users set LVDS mode and rely on fixed LVDS PLL programming. Device tree must supply the MMIO resource and `ref`, `pclk`, and `apb` resources.

## Risks

MIPI timing tables mix rate units across platform classes in this file: the max-1.5GHz table uses small numeric values while other tables use Hz-scale values, so table interpretation is sensitive to platform data. `inno_dsidphy_pll_calc_rate()` can leave cached PLL fields unchanged if no valid divider is found, yet the caller does not check for a zero return before programming. `power_on()` does not unwind clocks/runtime PM if an unsupported mode is selected after enabling resources. Lane enable uses `pdata->max_lanes`, not the configured lane count, so it can enable more analog lanes than a particular DSI mode uses.

## Test/Build Signals

Build requires generic PHY, MIPI D-PHY helpers, clocks, reset, runtime PM, OF, and platform APIs. Runtime validation should test MIPI mode at representative bit rates and lane counts for each platform data class, LVDS mode, invalid mode/configure ordering, PLL divider calculation, repeated power cycles, and suspend/resume interactions from display pipeline users.
