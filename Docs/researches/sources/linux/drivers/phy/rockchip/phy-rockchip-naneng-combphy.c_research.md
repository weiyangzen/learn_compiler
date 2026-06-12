# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c

## Purpose

This file implements the Rockchip NANENG combo PHY platform driver for PIPE-style PHY blocks that can be selected as PCIe, USB3, SATA, SGMII, or QSGMII depending on the consumer phandle argument. It supports several SoC generations through match-data tables: RK3528, RK3562, RK3568, RK3576, and RK3588.

The driver owns the common Linux PHY provider, then applies per-SoC and per-protocol register programming through MMIO PHY registers plus Rockchip GRF syscon fields.

## Important APIs/Data Structures

- `struct combphy_reg` describes a syscon bitfield by offset, start/end bits, and enable/disable values.
- `struct rockchip_combphy_grfcfg` groups all GRF bitfields needed for mode selection, reference-clock selection, pipe status, SATA/PCIe tuning, XPCS readiness, and USB port enablement.
- `struct rockchip_combphy_cfg` is OF match data containing the number of PHY instances, their physical base addresses, GRF layout, and the SoC-specific `combphy_cfg` callback.
- `struct rockchip_combphy_priv` is runtime state: selected `type`, instance `id`, MMIO base, bulk clocks, pipe/PHY GRF regmaps, reset, reference clock, and boolean DT properties `rockchip,enable-ssc` and `rockchip,ext-refclk`.
- `rockchip_combphy_ops` exposes `.init` and `.exit`; `rockchip_combphy_xlate()` consumes one phandle argument as the PHY type.
- `rockchip_combphy_param_write()` and `rockchip_combphy_updatel()` are the local helpers for GRF write-mask fields and MMIO masked updates.

## Control Flow

Probe obtains match data, maps the MMIO resource, derives a PHY instance id by comparing `res->start` against the SoC `phy_ids[]`, parses clocks and syscon phandles, asserts reset, creates a PHY, and registers an OF PHY provider with custom xlate.

`rockchip_combphy_xlate()` records the consumer-selected PHY type. On `.init`, the driver enables all clocks, dispatches to the SoC configuration callback for supported types, deasserts reset, and for USB3 polls `pipe_phy_status` for readiness. `.exit` disables clocks and asserts reset.

Each SoC callback first sets the GRF mode fields for the selected protocol, then programs reference-clock mode based on `clk_get_rate(priv->refclk)`, `rockchip,ext-refclk`, and protocol. It applies protocol-specific analog tuning through PHY MMIO registers and enables spread-spectrum clocking when `rockchip,enable-ssc` is present and the SoC/protocol/rate combination supports it.

## Dependencies

The driver depends on Linux PHY core, platform driver registration, reset controller APIs, bulk clock APIs, MMIO mapping, regmap/syscon, OF match data, DT binding constants from `dt-bindings/phy/phy.h`, and `linux/units.h` for clock-rate constants.

The DT node must provide a usable reference clock among the bulk clocks, `rockchip,pipe-grf`, `rockchip,pipe-phy-grf`, and a `phy` reset or legacy reset array. Optional properties are `rockchip,enable-ssc` and `rockchip,ext-refclk`.

## Integration Points

Consumers select the protocol through the single OF PHY phandle argument, using `PHY_TYPE_PCIE`, `PHY_TYPE_USB3`, `PHY_TYPE_SATA`, `PHY_TYPE_SGMII`, or `PHY_TYPE_QSGMII`.

The driver integrates with GRF syscon nodes for global muxing and status, SoC-specific MMIO register layouts for analog tuning, the reset framework for PHY reset sequencing, and clock providers for the reference clock rate.

OF compatibles are `rockchip,rk3528-naneng-combphy`, `rockchip,rk3562-naneng-combphy`, `rockchip,rk3568-naneng-combphy`, `rockchip,rk3576-naneng-combphy`, and `rockchip,rk3588-naneng-combphy`.

## Risks

The selected PHY type is stored globally in `priv->type`, so multiple consumers with conflicting types can overwrite the selection; the driver only warns. PHY id detection relies on exact resource start addresses matching the static `phy_ids[]` tables.

Clock-rate-sensitive programming has many SoC/protocol branches, so a wrong or missing refclk can silently select invalid PHY tuning. USB3 init only warns on pipe-ready timeout after reset deassertion, which may leave later failures to appear in the controller driver. The GRF write-mask helper assumes every `combphy_reg` descriptor is valid for the current SoC path.

## Test/Build Signals

Compile coverage comes from the platform driver and module metadata: `module_platform_driver(rockchip_combphy_driver)`, `MODULE_DEVICE_TABLE(of, rockchip_combphy_of_match)`, and `MODULE_LICENSE("GPL v2")`.

Runtime signals include probe errors for missing match data, clocks, syscon phandles, and reset controls; init errors for unsupported PHY type or failed SoC configuration; and the USB3 readiness warning `"wait phy status ready timeout"`.
