# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-dphy-rx0.c

## Purpose

This driver exposes the RK3399 MIPI Synopsys DPHY RX0 block for camera/ISP receive use. It validates MIPI D-PHY configuration, selects high-speed frequency tuning, programs GRF test-interface registers, and controls clocks for RX operation.

## Important APIs/Data Structures

`struct rk_dphy` stores the device, GRF regmap, bulk clocks, variant data, validated `phy_configure_opts_mipi_dphy`, and selected `hsfreq` code. `struct rk_dphy_drv_data` provides clock names, HS frequency range table, and GRF register descriptors. `struct dphy_reg` describes high-word-update GRF fields.

`rk_dphy_ops` implements `.init`, `.exit`, `.configure`, `.power_on`, and `.power_off`. The main helpers are `rk_dphy_write_grf()` for masked GRF writes, `rk_dphy_write()` for D-PHY test interface writes, and `rk_dphy_enable()` for lane/test setup.

## Control Flow

Probe requires a parent syscon node, allocates state, resolves the parent GRF regmap, obtains RK3399 variant data, prepares an array of three clocks (`dphy-ref`, `dphy-cfg`, `grf`), creates one PHY, and registers a simple OF provider.

`configure()` validates MIPI D-PHY options, computes `hs_clk_rate` in Mbps, selects the first matching `hsfreq_range`, stores the config, and fails if no range matches. `init()` prepares all clocks; `power_on()` enables clocks and programs RX mode, enabled lanes, test clear/clock sequencing, HS RX controls for the clock lane and data lanes, and THS settle threshold. `power_off()` disables RX lanes and clocks. `exit()` unprepares clocks.

## Dependencies

The file depends on generic PHY, MIPI D-PHY helpers, platform device, OF, clock bulk APIs, syscon/regmap, delays, and RK3399 GRF layout. It matches `rockchip,rk3399-mipi-dphy-rx0`.

## Integration Points

Camera/ISP pipeline drivers configure and power the PHY via generic PHY calls. The PHY node must sit under a GRF syscon parent and provide the required clocks. The MIPI receiver must supply valid lane count and HS clock rate before power-on.

## Risks

The HS frequency selector treats `hsfreq == 0` as failure, but the first table entry uses cfg bit `0x00`; very low valid rates at that entry can therefore fail configuration. GRF register writes warn and skip if descriptor offset is zero, so descriptor errors can become partial setup. The test-interface sequence assumes `TESTCLK` state as described in the comment; unexpected reset state can break programming.

## Test/Build Signals

Compile coverage requires `GENERIC_PHY_MIPI_DPHY`, clock, regmap, syscon, OF, and platform APIs. Runtime validation should cover configuration at representative HS rates, one to four lanes, clock prepare/enable balancing, and successful ISP capture after power-on. Negative tests should verify invalid D-PHY configs and out-of-range HS rates return errors.
