# Research: sources/linux/drivers/phy/cadence/phy-cadence-sierra.c

## Purpose
This file implements the Cadence Sierra multi-protocol PHY driver. It supports PCIe, USB3, SGMII, and QSGMII lane configurations, handles single-link and two-link multilink programming, creates internal PLL/refclk clock providers, manages resets and clocks, and registers child PHYs for devicetree consumers.

## Important APIs/data structures
The main device state is `struct cdns_sierra_phy`, which stores init data, per-lane `struct cdns_sierra_inst` entries, reset controls, multiple regmaps/regmap fields, input and generated clocks, subnode count, lane count, autoconfiguration state, and already-configured state. `struct cdns_sierra_inst` records each child PHY's type, lane count, first lane, link reset, and SSC mode. `struct cdns_sierra_data` maps PHY/protocol/SSC combinations to `struct cdns_sierra_vals` register tables. Clock support is represented by `struct cdns_sierra_pll_mux`, `struct cdns_sierra_derived_refclk`, and their `clk_ops`. The driver PHY ops are `cdns_sierra_phy_init()`, `cdns_sierra_phy_on()`, `cdns_sierra_phy_off()`, and `cdns_sierra_phy_reset()`, with `noop_ops` used when hardware is already configured.

## Control flow
Probe requires at least one child node, selects Cadence or TI init-data maps from the compatible string, maps MMIO, creates regmaps for common, lane, PCS, and PMA CDB blocks, allocates regmap fields, gets optional reference-divider clocks, registers internal PLL mux and derived-refclk providers, enables PLL clocks, checks whether the PMA common block is already ready, and, if not, enables the main PHY clock and obtains device resets. It validates the macro ID, reads `cdns,autoconf`, creates one PHY per `phy` or `link` child, parses `reg`, `cdns,num-lanes`, `cdns,phy-type`, and optional `cdns,ssc-mode` when not autoconfigured, and optionally preconfigures two-link multilink mode. Per-PHY init writes selected register tables for single-link non-autoconfigured hardware. Power-on deasserts device and link resets, polls isolation status for PCIe/USB, waits for common-ready, then waits for lane PLL lock. Power-off asserts the link reset, and remove asserts resets, disables clocks, releases child reset controls, and unregisters clocks.

## Dependencies
The driver depends on generic PHY, clock provider APIs, reset controller APIs, platform MMIO, PM runtime, regmap/regmap-field, devicetree child nodes, and dt-bindings for standard PHY types plus Cadence Sierra output clock IDs. `CONFIG_PHY_CADENCE_SIERRA` requires OF, MMIO, reset controller, and common clock support. It expects child reset controls and correctly described lane/protocol properties unless `cdns,autoconf` or preconfigured hardware is used.

## Integration points
Compatible strings `cdns,sierra-phy-t0` and `ti,sierra-phy-t0` select different register offset shifts and protocol table variants. Child PHY nodes are exported through `of_phy_simple_xlate` to PCIe, USB3, SGMII, and QSGMII consumers. The driver also exports three clocks through OF: `pll_cmnlc`, `pll_cmnlc1`, and `refclk_der`, with mux parents named `pll0_refclk` and `pll1_refclk`.

## Risks
The lane and protocol tables are large and indexed by PHY type, paired PHY type, and SSC mode; missing table entries can silently skip programming for a valid-looking configuration. Only two subnodes are supported for multilink, and `num_lanes` is checked only against `SIERRA_MAX_LANES`, so overlapping lane ranges depend on accurate devicetree descriptions. Reset and clock ordering is delicate: already-configured, autoconf, single-link, and multilink paths intentionally do different amounts of programming. Poll timeouts for isolation, common-ready, or PLL lock indicate hardware sequencing, clock, or table problems but do not identify the exact register mismatch.

## Test/build signals
Build signals include successful compilation with `CONFIG_PHY_CADENCE_SIERRA` and the reset/clock/regmap dependencies. Runtime signals include macro ID match, registered output clocks, successful child PHY creation, no PLL/common-ready timeout during power-on, correct behavior for both Cadence and TI compatibles, and successful PCIe/USB3/SGMII/QSGMII link bring-up for single-link and supported two-link multilink devicetree layouts.
