# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-pcie.c

## Purpose

This file implements the older Rockchip PCIe PHY driver used by `rockchip,rk3399-pcie-phy`. It exposes either one legacy PHY or up to four per-lane PHY instances, controls lane idle state through GRF registers, and sequences the shared PHY reset and PLL readiness checks.

## Important APIs/Data Structures

- `PHY_MAX_LANE_NUM` defines the four possible PCIe lanes.
- `struct rockchip_pcie_data` holds GRF offsets for the PCIe config, status, and lane-off registers.
- `struct phy_pcie_instance` stores a `struct phy *` and lane index for each exported PHY.
- `struct rockchip_pcie_phy` stores the shared GRF regmap, ref clock, reset, lane instances, match data, mutex, and `init_cnt`/`pwr_cnt` reference counters.
- `phy_wr_cfg()` writes PHY internal config address/data through the GRF config register with write-enable pulses.
- `ops` exposes `.init`, `.exit`, `.power_on`, and `.power_off`.

## Control Flow

Probe gets the parent syscon regmap, allocates shared state, loads RK3399 match data, initializes the mutex, gets the `phy` reset and enabled `refclk`, reads `#phy-cells`, and creates either one PHY or four lane PHYs. It registers a custom xlate callback so consumers with an argument receive the requested lane.

`.init` is reference-counted and asserts the shared PHY reset on the first user. `.power_on` clears the lane idle bit for the instance, deasserts reset for the first powered lane, polls for PLL lock, writes clock-test and 100 MHz PLL configuration, waits for PLL output state, and polls for relock. `.power_off` sets lane idle, and when the last lane powers off it asserts reset.

## Dependencies

The driver depends on the Linux PHY core, platform driver framework, reset framework, enabled ref clock acquisition, mutex guarding, `regmap_read_poll_timeout()`, and a parent GRF syscon node.

It uses `linux/hw_bitfield.h` write-mask helpers for GRF fields and `linux/property.h`/OF APIs for device-tree interpretation.

## Integration Points

The DT compatible is `rockchip,rk3399-pcie-phy`. A zero `#phy-cells` node is treated as a legacy one-PHY model; nonzero cells allow lane-indexed PHY lookup up to four lanes. The driver expects the GRF syscon at the parent node and a reset named `phy`.

Consumers call the generic PHY APIs to initialize, power on/off, and release the PCIe PHY. Lane-specific idle writes are shifted by the per-instance index.

## Risks

The shared reset is guarded by counters, so mismatched power-on/off or init/exit calls can leave the PHY in the wrong state. `rockchip_pcie_phy_exit()` decrements `init_cnt` but has no reset deassert or underflow protection beyond the simple decrement path.

PLL timeouts use large fixed polling windows because no documented timing is available. The xlate path warns and returns `-ENODEV` only for lane indexes at or above four; it does not validate against how many PHYs probe actually created beyond the legacy selection behavior.

## Test/Build Signals

Build signals are `module_platform_driver(rockchip_pcie_driver)`, `MODULE_DEVICE_TABLE(of, rockchip_pcie_phy_dt_ids)`, and `MODULE_LICENSE("GPL v2")`.

Runtime diagnostics include missing GRF syscon, missing reset, failed ref clock, failed PHY creation, reset assertion/deassertion errors, `"pll lock timeout!"`, `"pll output enable timeout!"`, and `"pll relock timeout!"`.
