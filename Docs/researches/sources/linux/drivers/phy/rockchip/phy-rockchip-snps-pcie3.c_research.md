# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c

## Purpose

This file implements the Rockchip Synopsys PCIe 3.0 PHY driver for RK3568 and RK3588. It handles common PHY initialization, clock/reset sequencing, PCIe RC/EP mode recording, lane aggregation or bifurcation configuration, and SRAM initialization polling.

## Important APIs/Data Structures

- `struct rockchip_p3phy_priv` stores per-device state: SoC ops, MMIO base, selected RC/EP mode, PCIe 3.0 PHY mode, PHY/PIPE GRF regmaps, reset, bulk clocks, lane layout, and per-lane RX common refclk mode flags.
- `struct rockchip_p3phy_ops` abstracts SoC-specific initialization through `phy_init`.
- `rockchip_p3phy_ops` exposes `.init`, `.exit`, and `.set_mode`.
- RK3568 and RK3588 register macros describe GRF mode bits, bifurcation flags, SRAM init status bits, and optional PHP GRF PCIe selection.

## Control Flow

Probe maps MMIO, loads SoC ops from match data, looks up `rockchip,phy-grf`, optionally looks up `rockchip,pipe-grf` for RK3588, reads `data-lanes`, reads optional `rockchip,rx-common-refclk-mode`, creates the PHY, gets optional exclusive reset `phy`, obtains all clocks, and registers a simple OF PHY provider.

`.set_mode` accepts `PHY_MODE_PCIE_RC` and `PHY_MODE_PCIE_EP`, storing the submode without changing hardware. `.init` enables all clocks, asserts reset, delays briefly, then calls the SoC init callback. `.exit` disables clocks and asserts reset.

RK3568 init deasserts PMA output clamp mode, derives whether bifurcation is needed from `data-lanes`, writes the bifurcation bit, deasserts reset, and polls `GRF_PCIE30PHY_STATUS0` for SRAM init done. RK3588 init programs RX common-refclk mode for four lane registers, deasserts clamp mode, computes aggregation/bifurcation flags from `data-lanes`, updates common mode bits and optional PHP GRF lane selection, deasserts reset, and polls both PHY status registers for SRAM init done.

## Dependencies

The driver depends on Linux PHY and PCIe PHY mode definitions, platform devices, bulk clocks, reset controls, syscon regmaps, OF properties, MMIO mapping, and `regmap_read_poll_timeout()`.

Required DT resources include MMIO, `rockchip,phy-grf`, clocks, and usually a `phy` reset. Optional resources are `rockchip,pipe-grf`, `data-lanes`, and `rockchip,rx-common-refclk-mode`.

## Integration Points

OF compatibles are `rockchip,rk3568-pcie3-phy` and `rockchip,rk3588-pcie3-phy`. Consumers use the generic PHY APIs and may set RC or EP mode through `phy_set_mode_ext()`.

The `data-lanes` property is the main integration contract for lane aggregation versus bifurcation. RK3588 can additionally coordinate one-lane PCIe selection through the PHP/PIPE GRF when available.

## Risks

The driver records RC/EP mode but does not otherwise use it in hardware configuration, so any future mode-specific requirement would need new handling. Missing `data-lanes` defaults to aggregation, which is backward compatible but may hide DT omissions.

The optional reset can be absent; the code still calls reset assert/deassert helpers, relying on optional reset semantics. RK3588 status polling ORs two poll return values, which reports failure if either PHY status does not become ready. Bad refclk, power, or lane DT can surface only as the generic `"lock failed"` SRAM init error.

## Test/Build Signals

Build signals are `module_platform_driver(rockchip_p3phy_driver)`, `MODULE_DEVICE_TABLE(of, rockchip_p3phy_of_match)`, and `MODULE_LICENSE("GPL")`.

Runtime diagnostics include missing match data, missing GRF, `data-lanes` or RX common-refclk property read errors, failed PHY creation, failed reset acquisition, missing clocks, failed bulk clock enable, and SRAM init lock failures that advise checking input refclk and power supply.
