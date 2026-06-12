# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c

## Purpose

This file implements a Samsung MIPI DC-PHY driver for Rockchip RK3576 and RK3588. In the current implementation the D-PHY path is functional, while C-PHY is explicitly left unsupported with `-EOPNOTSUPP`.

The driver configures bias blocks, PLL parameters, high-speed lane timing, lane drive strength, runtime clocks, and reset sequencing for MIPI D-PHY transmit operation.

## Important APIs/Data Structures

- `struct hs_drv_res_cfg` stores platform-specific high-speed clock/data lane pull-up and pull-down drive strengths.
- `struct samsung_mipi_dcphy_plat_data` provides SoC match data: drive-strength config and maximum D-PHY lane rate.
- `struct samsung_mipi_dcphy` holds clocks, reset controls, register maps, selected PHY type, lane count, platform data, and calculated PLL state.
- `struct samsung_mipi_dphy_timing` and `samsung_mipi_dphy_timing_table[]` map lane Mbps ranges to D-PHY timing register values.
- `samsung_mipi_dcphy_ops` exposes `.configure`, `.power_on`, `.power_off`, `.init`, and `.exit`.
- `samsung_mipi_dcphy_xlate()` accepts a single PHY type argument and stores it in `samsung->type`.

## Control Flow

Probe maps MMIO, initializes a regmap, gets the GRF syscon, retrieves `ref` and `pclk`, gets four reset controls (`m_phy`, `s_phy`, `apb`, `grf`), creates the PHY, enables runtime PM, and registers the custom OF PHY provider.

`.init` resumes runtime PM, enabling `pclk` and `ref_clk`; `.exit` puts runtime PM. `.configure` reads MIPI D-PHY options, clamps lanes to four, calculates the closest PLL output for `hs_clk_rate`, updates `opts->mipi_dphy.hs_clk_rate`, and enables SSC parameters for rates above 2.5 Gbps when calculation succeeds.

`.power_on` toggles APB reset, then for D-PHY configures bias, PLL, clock-lane timing, data-lane timing, waits for PLL lock, enables the requested lanes, deasserts the main PHY reset, and waits for initial skew calibration. `.power_off` disables lanes and PLL.

## Dependencies

This driver depends on PHY core configuration options for MIPI D-PHY, regmap MMIO, syscon GRF access, runtime PM, clock APIs, reset controls, OF match data, and bitfield helpers.

It expects device-tree resources for the MMIO block, `rockchip,grf`, clocks named `ref` and `pclk`, and resets named `m_phy`, `s_phy`, `apb`, and `grf`.

## Integration Points

OF compatibles are `rockchip,rk3576-mipi-dcphy` and `rockchip,rk3588-mipi-dcphy`; each maps to different D-PHY drive strengths and maximum lane rates.

Consumers select the PHY type through a one-cell phandle argument. The supported active type is `PHY_TYPE_DPHY`. Consumers configure the link through `union phy_configure_opts` MIPI D-PHY fields before power-on.

## Risks

C-PHY mode is not implemented, so any consumer selecting a non-DPHY type will fail power operations. The PLL round-rate loop increases the requested rate until a valid solution is found; platform maximum rate clamps output, but bad clock inputs can still produce no usable configuration and return zero if parent rate is zero.

Lane count is clamped to four but not rejected when the input asks for more lanes. SSC enable is conditional on a successful modulation calculation; failure only prevents SSC, not the base PLL setup. Reset `s_phy` and `grf_apb_rst` are acquired but not visibly used in the power sequence shown in this file.

## Test/Build Signals

Build signals are `module_platform_driver(samsung_mipi_dcphy_driver)`, `MODULE_DEVICE_TABLE(of, samsung_mipi_dcphy_of_match)`, and `MODULE_LICENSE("GPL")`.

Runtime diagnostics include failures to initialize regmap, find `rockchip,grf`, acquire clocks/resets, create/register the PHY, enable runtime PM, enable clocks, lock the PLL, and calculate SSC modulation parameters.
