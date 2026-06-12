# Research: sources/linux/drivers/phy/phy-core-mipi-dphy.c

## Purpose
This file provides generic MIPI D-PHY timing calculation and validation helpers for PHY drivers. It translates pixel-clock or high-speed clock inputs into `struct phy_configure_opts_mipi_dphy` timing values and validates caller-provided timing against the MIPI D-PHY v1.2 ranges.

## Important APIs/Data Structures
The central structure is `struct phy_configure_opts_mipi_dphy`. Exported APIs are `phy_mipi_dphy_get_default_config()`, `phy_mipi_dphy_get_default_config_for_hsclk()`, and `phy_mipi_dphy_config_validate()`. Timing values are expressed in picoseconds or protocol unit counts, and UI is computed from `PSEC_PER_SEC / hs_clk_rate` using `do_div()`.

## Control Flow
`phy_mipi_dphy_calc_config()` rejects a NULL config pointer, derives `hs_clk_rate` from pixel clock, bits per pixel, and lanes if not supplied, computes UI, and fills a conservative timing configuration. The hs-clock variant rejects zero hs-clock rate before calling the shared calculator. Validation recomputes UI from `cfg->hs_clk_rate` and checks each timing field against specification-derived minimums, maximums, or equality relations such as `ta_get == 5 * lpx`.

## Dependencies
The file depends on core kernel arithmetic helpers, time constants, and public PHY MIPI D-PHY headers. It has no platform hardware dependency and is consumed by DSI/CSI PHY drivers.

## Integration Points
Drivers can call the default-config helpers before `phy_configure()` and use `phy_mipi_dphy_config_validate()` in their `.validate` or `.configure` callbacks. The exported symbols are non-GPL `EXPORT_SYMBOL`, making them generic framework utilities.

## Risks
There is no explicit divide-by-zero guard for `lanes` in the pixel-clock path or for `cfg->hs_clk_rate` in validation, so callers must pass valid link parameters. The defaults intentionally pick minimum/legal values and may not match platform tuning requirements.

## Test/Build Signals
Build signal is successful linkage against `linux/phy/phy-mipi-dphy.h`. Functional signal is downstream PHY drivers accepting default configs and validation rejecting out-of-range timing.
