# Research: sources/linux/drivers/phy/cadence/cdns-dphy-rx.c

## Purpose
This file implements a Cadence MIPI D-PHY receiver driver. It configures receive bands from the requested MIPI D-PHY high-speed clock, starts/stops the RX state machine, waits for clock and data lanes to become ready, and registers a generic PHY provider for devicetree consumers.

## Important APIs/data structures
The driver state is `struct cdns_dphy_rx`, containing mapped registers, device pointer, and the created PHY. `struct cdns_dphy_rx_band` defines supported bit-rate bands, and `bands[]` maps Mbps ranges to band-control indices. `struct cdns_dphy_soc_data` and `cdns_dphy_socinfo[]` handle SoC-specific common reset behavior for J721E SR1.0. The key PHY ops are `cdns_dphy_rx_power_on()`, `cdns_dphy_rx_power_off()`, `cdns_dphy_rx_configure()`, and `cdns_dphy_rx_validate()`.

## Control flow
Probe maps the first MMIO resource, creates one PHY with `cdns_dphy_rx_ops`, attaches driver data, registers an OF PHY provider, and enables runtime PM management. Validation rejects non-`PHY_MODE_MIPI_DPHY` modes, checks that the requested high-speed clock maps to a supported receive band, and delegates MIPI D-PHY option validation. Configure optionally asserts common reset through `DPHY_LANE`, verifies lane count between one and four, programs left and right band-control fields, writes mandated power-island timing values, and polls the clock lane plus each requested data lane for readiness. Power-on sets RX mode and starts the state machine; power-off clears the state-machine register.

## Dependencies
The file depends on Linux bitfield helpers, MMIO access, polling helpers, generic PHY, MIPI D-PHY option validation, platform resources, runtime PM, and `soc_device_match()` for the J721E SR1.0 quirk. It expects the consumer to pass valid `union phy_configure_opts` with MIPI D-PHY lane count and `hs_clk_rate`.

## Integration points
The OF compatible string is `cdns,dphy-rx`, and consumers obtain the PHY through `of_phy_simple_xlate`. Camera/CSI-2 receiver stacks configure the PHY using generic MIPI D-PHY options before enabling receive operation. The Kconfig symbol `PHY_CADENCE_DPHY_RX` selects the generic MIPI D-PHY helper support needed by this file.

## Risks
Band selection converts `hs_clk_rate` to Mbps and doubles it for DDR; an incorrect consumer rate unit causes `-EOPNOTSUPP` or wrong band programming. The lane-ready poll has a 100 ms timeout and returns on the first lane failure, so hardware clock/reset sequencing problems surface as configure failures. The SoC quirk logic depends on `soc_device_match()` data and may skip or apply common reset differently on revisions not listed.

## Test/build signals
Build signals include successful compilation with `CONFIG_PHY_CADENCE_DPHY_RX` and `GENERIC_PHY_MIPI_DPHY`. Runtime signals include successful probe for `cdns,dphy-rx`, validate/configure acceptance for supported lane/rate combinations, timeout diagnostics for lane readiness failures, and correct power-on/off writes observed by a CSI-2 receiver using the PHY.
