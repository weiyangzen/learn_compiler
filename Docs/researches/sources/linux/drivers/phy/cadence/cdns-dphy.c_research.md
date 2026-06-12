# Research: sources/linux/drivers/phy/cadence/cdns-dphy.c

## Purpose
This file implements a Cadence MIPI D-PHY transmitter driver. It derives PLL configuration from MIPI D-PHY timing options and reference clocks, supports reference and TI J721E-specific register programming hooks, controls clocks and the TX state machine, and exposes a generic PHY provider.

## Important APIs/data structures
`struct cdns_dphy` holds current configuration, mapped registers, `psm` and `pll_ref` clocks, the selected operations table, the PHY object, and configured/powered flags. `struct cdns_dphy_cfg` stores PLL dividers, achieved high-speed clock rate, and lane count. `struct cdns_dphy_ops` abstracts SoC-specific hooks for probe/remove, PSM divider, clock-lane routing, PLL programming, wakeup timing, PLL lock polling, and common-ready polling. The important PHY callbacks are `cdns_dphy_configure()`, `cdns_dphy_validate()`, `cdns_dphy_power_on()`, and `cdns_dphy_power_off()`.

## Control flow
Probe selects `ref_dphy_ops` or `j721e_dphy_ops` from the OF match data, maps registers, gets `psm` and `pll_ref` clocks, optionally runs a SoC probe hook, creates the PHY, and registers an OF provider. Configure validates MIPI D-PHY options, calculates PLL dividers from `pll_ref_clk` and requested `hs_clk_rate`, updates the effective rate and wakeup time in the options, and marks the PHY configured. Power-on requires prior configuration and an unpowered state, enables both clocks, programs the PSM divider near 1 MHz, chooses the left clock-lane configuration, writes PLL config, computes and writes TX band control, starts the TX state machine, then polls optional PLL-lock and common-ready hooks. Power-off disables clocks and clears the state-machine enable bit.

## Dependencies
The driver depends on generic PHY, generic MIPI D-PHY validation, platform MMIO, clock APIs, bitfield helpers, polling helpers, and reset headers. It requires devicetree clock names `psm` and `pll_ref`, and compatible strings `cdns,dphy` or `ti,j721e-dphy` to select the proper register programming hooks.

## Integration points
Display or DSI controller drivers consume this PHY through `of_phy_simple_xlate` and configure it with `PHY_MODE_MIPI_DPHY`. `CONFIG_PHY_CADENCE_DPHY` builds this file and selects `GENERIC_PHY_MIPI_DPHY`. The TI J721E path writes WIZ wrapper registers and polls WIZ lock/ready status, while the reference path writes the Cadence common PLL and PSM registers directly.

## Risks
The PLL calculation rejects reference clocks outside 9.6 MHz to below 150 MHz and data-lane rates outside 80 Mbps to 2.5 Gbps, so board clock descriptions must be accurate. `clk_prepare_enable()` return values are not checked individually before later setup, which can make clock-provider failures harder to attribute. `is_powered` and `is_configured` are simple flags without locking, so consumers must follow normal PHY framework sequencing. Unsupported rates fail during validate/configure or band lookup.

## Test/build signals
Build signals include compilation under `CONFIG_PHY_CADENCE_DPHY` with MIPI D-PHY helpers. Runtime signals include probe success with both required clocks, validate/configure returning an adjusted `hs_clk_rate` and `wakeup`, successful power-on without PLL-lock or common-ready timeout errors, and clean power-off disabling the TX state machine and clocks.
