# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-inno-csidphy.c

## Purpose

This driver supports Rockchip Innosilicon MIPI CSI D-PHY receiver blocks. It validates MIPI D-PHY receive configuration, selects HS frequency tuning, powers and resets the PHY, enables lanes, optionally enables calibration at high data rates, and manages variant-specific GRF fields and resets.

## Important APIs/Data Structures

`struct rockchip_inno_csidphy` stores the device, PHY MMIO base, `pclk`, GRF regmap, reset controls, variant data, validated MIPI D-PHY config, and selected `hsfreq`. `struct dphy_drv_data` carries power-control offsets, THS-settle and calibration offsets, HS frequency tables, GRF register tables, and reset names. `struct dphy_reg` describes valid high-word-update GRF fields.

`rockchip_inno_csidphy_ops` implements `.init`, `.exit`, `.configure`, `.power_on`, and `.power_off`. Helpers include `write_grf_reg()` and `rockchip_inno_csidphy_ths_settle()`.

## Control Flow

Probe selects match data, resolves the `rockchip,grf` syscon phandle, maps the PHY resource, gets `pclk`, obtains variant reset controls, creates one PHY, registers a simple OF provider, and enables runtime PM.

`configure()` validates MIPI D-PHY options, converts HS clock to Mbps, chooses the first matching HS frequency table entry, and stores config. `init()` prepares `pclk`; `power_on()` enables `pclk`, resumes runtime PM, performs analog and digital reset sequencing, clears forced RX mode, optionally enables calibration when data rate exceeds 1500 Mbps and the variant has calibration registers, writes clock/data THS-settle values, and enables the clock and configured data lanes through GRF fields. `power_off()` disables lanes, powers down LDO/PLL when applicable, drops runtime PM, and disables `pclk`. `exit()` unprepares the clock.

## Dependencies

The driver depends on generic PHY, MIPI D-PHY helpers, platform device, OF, syscon/regmap, runtime PM, reset bulk APIs, clock framework, MMIO access, and delays. It supports compatible strings for PX30, RK1808, RK3326, RK3368, RK3568, and RK3588 CSI D-PHY blocks.

## Integration Points

Camera receiver drivers consume the PHY through generic PHY calls and must configure MIPI D-PHY options before power-on. Device tree supplies `rockchip,grf`, the mapped PHY region, `pclk`, reset lines such as `apb` and optionally `phy`, and a compatible string that selects the register layout.

## Risks

As with the Synopsys RX0 driver, `hsfreq == 0` is treated as invalid even though some tables contain zero as a valid low-rate code. Variant data controls offsets and optional GRF fields; a wrong compatible can skip needed lane enable, power control, calibration, or reset behavior. Power-on failure after runtime PM resume and clock enable does not have a local rollback path in every branch, so callers should handle error recovery. High-rate calibration only runs above 1500 Mbps and only on variants with a calibration offset.

## Test/Build Signals

Build requires `GENERIC_PHY_MIPI_DPHY`, reset, PM runtime, regmap/syscon, clock, OF, and platform support. Runtime validation should cover each compatible family, all supported lane counts, HS rates below and above 1500 Mbps, reset acquisition, runtime PM balance, and camera capture after power cycling.
