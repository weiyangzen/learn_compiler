# Research: sources/linux/drivers/phy/cadence/phy-cadence-torrent.c

## Purpose

This file implements the Cadence Torrent SD0801/Torrent PHY platform driver. It exposes one or more generic PHY instances from child `phy` device-tree nodes and programs the shared SerDes, lane, PCS, PMA, and DisplayPort DPTX register blocks for DisplayPort, PCIe, USB3, SGMII, QSGMII, USXGMII, and XAUI use cases. It also registers three output clocks for Torrent reference-clock routing.

The driver supports both single-link and multi-link configurations. Multi-link support is table-driven and handles combinations such as PCIe plus USB, PCIe plus SGMII/QSGMII, DP plus PCIe/USB, USXGMII dual-refclk modes, and TI-specific J721E/J7200 mappings.

## Important APIs and Data Structures

- `struct cdns_torrent_phy` is the global device state. It owns MMIO bases, reference clocks, resets, initialized regmaps/regmap fields, output clock data, protocol bitmask, `already_configured`, and the `phys[MAX_NUM_LANES]` child PHY descriptors.
- `struct cdns_torrent_inst` is per-link state: generic PHY handle, master lane, protocol type, lane count, link reset, and SSC mode.
- `struct cdns_torrent_data` selects SoC-specific offset shifts and value tables. `cdns_map_torrent`, `ti_j721e_map_torrent`, and `ti_j7200_map_torrent` are selected by OF compatible strings.
- `struct cdns_torrent_vals_table`, `struct cdns_torrent_vals_entry`, and `struct cdns_torrent_vals` provide key-based register programming tables. Keys encode refclk0, refclk1, link0 type, link1 type, and SSC mode.
- Custom regmap accessors (`cdns_regmap_write`, `cdns_regmap_read`, `cdns_regmap_dptx_write`, `cdns_regmap_dptx_read`) adapt 16-bit SD0801 CDB and 32-bit DPTX MMIO access to regmap APIs.
- `cdns_torrent_phy_ops` implements `.init`, `.configure`, `.power_on`, and `.power_off`.
- The internal clock providers use `struct clk_hw`: derived refclk, received refclk, and muxable refclk-driver output.

## Control Flow

Probe starts in `cdns_torrent_phy_probe()`. It gets match data, maps the SD0801 resource, creates CDB regmaps and regmap fields, registers Torrent output clocks, acquires the global PHY/APB resets and reference clocks, and detects whether the PHY is already configured by reading `PHY_PMA_CMN_CTRL1`.

The probe then iterates available child nodes named `phy`. For each child it acquires a link reset array, reads `reg` as the master lane, reads `cdns,phy-type`, reads `cdns,num-lanes`, optionally reads `cdns,ssc-mode`, and creates a generic PHY. DP children also validate lane count and `cdns,max-bit-rate`, map the DPTX resource, initialize the DPTX regmap and DP regfields, and set generic PHY attributes for DP mode.

For single-link operation, `cdns_torrent_phy_init()` applies table-driven common, lane, PCS, PMA, TX, and RX register values for the selected protocol and refclk. DP single-link then calls `cdns_torrent_dp_init()`, which validates refclk, selects PLLs, initializes DP common state, waits for PMA readiness, and transitions lanes through DP power states.

For multi-link operation, probe calls `cdns_torrent_phy_configure_multilink()` before registering the PHY provider. That function derives the two protocol roles, handles PCIe multilink as `TYPE_PCIE_ML` when exactly two PCIe links are present, programs table entries protocol-by-protocol and lane-by-lane, selects the DP PLL when DP participates, deasserts link resets, restores internal PCIe type markers, and finally deasserts the global PHY reset.

Runtime DP reconfiguration is handled by `cdns_torrent_dp_configure()`. It validates requested DP link rate, lane count, and voltage/pre-emphasis combinations, then optionally changes lanes, reprograms rate/PLL/VCO state, and writes voltage coefficients from `vltg_coeff`.

Power management uses noirq suspend/resume hooks. Suspend records the refclk-driver parent, asserts PHY/APB/link resets, and disables reference clocks unless firmware had left the PHY already configured. Resume restores the refclk-driver parent, enables refclks/APB, and re-runs multi-link configuration when needed.

## Dependencies

The driver depends on Linux generic PHY, platform device, device tree, regmap, reset control, common clock framework, polling helpers, and MMIO APIs. It consumes `dt-bindings/phy/phy.h` and `dt-bindings/phy/phy-cadence.h` protocol constants.

Device tree must provide compatible strings `cdns,torrent-phy`, `ti,j721e-serdes-10g`, or `ti,j7200-serdes-10g`, SD0801 MMIO resource 0, DPTX MMIO resource 1 for DP, child `phy` nodes, resets, `refclk`, optional `pll1_refclk`, and optional `phy_en_refclk`.

## Integration Points

The driver registers a generic PHY provider through `devm_of_phy_provider_register()` using `of_phy_simple_xlate()`. Consumers select a child PHY node and then invoke generic PHY operations.

The clock framework sees three output clocks, indexed by Cadence Torrent clock IDs: `refclk-driver`, `refclk-der`, and `refclk-rec`. The driver also coordinates with reset providers for global PHY reset, optional APB reset, and per-link reset arrays.

The table data encodes most SoC/protocol integration policy. Adding a new protocol combination or SoC variant requires compatible match data plus register-value tables, not just probe changes.

## Risks

The driver is highly table-sensitive. Incorrect key coverage, register offsets, offset shifts, or table ordering can silently misconfigure SerDes state; `link_cmn_vals` assumes its first entry corresponds to `PHY_PLL_CFG`.

Multi-link configuration has strict representation rules: at most two protocol types are accepted, more than two PCIe links are rejected, and some combinations intentionally map to `NULL` table values. Device-tree lane counts must not exceed four total lanes.

DP dynamic configuration has several timing and polling dependencies: PLL disable/enable, power-state acknowledgments, PMA common readiness, and DPTX PLL clock enable acknowledgments. Timeout paths are present, but hardware stuck states may leave partial configuration.

Reference clock support is restricted to 19.2 MHz, 25 MHz, 100 MHz, and 156.25 MHz, with DP init limited to 19.2, 25, and 100 MHz, and DP multi-link limited to 100 MHz.

## Test and Build Signals

Build coverage comes from enabling the Cadence Torrent PHY driver in the kernel PHY subsystem configuration and compiling this platform driver with generic PHY, regmap, reset, and common clock support. Important compile signals are OF match data type correctness, table symbol availability, and clock/regmap field registration.

Runtime smoke signals include successful probe, creation of all child PHYs, no `Invalid lane configuration` or `Unsupported protocol` errors, successful `of_clk_add_hw_provider()`, and no polling timeout messages for CMN ready, PMA common ready, PHY status ready, or DP PLL acknowledgments.

Useful hardware tests are DP link training at each supported rate and lane count, PCIe/USB/SGMII/QSGMII link bring-up in both single-link and multi-link device-tree descriptions, suspend/resume with clock parent preservation, and boot on firmware-preconfigured hardware where `already_configured` is true.
