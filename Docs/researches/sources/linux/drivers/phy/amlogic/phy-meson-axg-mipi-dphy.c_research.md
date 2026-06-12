# Research: sources/linux/drivers/phy/amlogic/phy-meson-axg-mipi-dphy.c

## Purpose
This driver exposes the digital MIPI D-PHY block on Amlogic Meson AXG as a Linux generic PHY provider. It programs DSI byte-clock generation, MIPI timing registers, lane power state, and reset sequencing while delegating analog electrical setup to a separate `analog` PHY.

## Important APIs/Data Structures
`struct phy_meson_axg_mipi_dphy_priv` holds the device, MMIO-backed regmap, `pclk`, reset, analog PHY, and cached `phy_configure_opts_mipi_dphy`. The key PHY ops are `.configure`, `.init`, `.exit`, `.power_on`, and `.power_off`. Register definitions cover `MIPI_DSI_PHY_CTRL`, lane control/status, and timing registers through `MIPI_DSI_TEST_CTRL1`.

## Control Flow
Probe maps the first platform resource, wraps it in a regmap, gets `pclk`, reset `phy`, and the named `analog` PHY, enables the clock, deasserts reset, creates the generic PHY, and registers `of_phy_simple_xlate`. Initialization calls `phy_init()` on the analog PHY and resets the digital block. Configure validates MIPI D-PHY options, forwards the same options to the analog PHY, then caches them. Power-on powers the analog PHY, enables DSI clocks/dividers, computes byte-clock timing from `hs_clk_rate`, writes clock/HS/LP/init/wakeup watchdog timings, powers only the configured data lanes, and syncs `txclkesc`. Power-off disables lanes, asserts soft reset, and powers off the analog PHY.

## Dependencies
The driver depends on generic PHY, regmap MMIO, clocks, reset controls, and a second provider named `analog`. It uses `phy_mipi_dphy_config_validate()` for MIPI timing validation.

## Integration Points
The OF compatible is `amlogic,axg-mipi-dphy`. Consumers are expected to call `.configure` with MIPI D-PHY options before enabling the PHY. The analog provider is typically the AXG MIPI/PCIe analog PHY.

## Risks
`hs_clk_rate` is used as a divisor after validation; incorrect or missing configure calls would leave stale zero timing. The probe enables `pclk` and deasserts reset without a devm cleanup path if later probe steps fail. Register timing values are tightly coupled to the DSI host configuration.

## Test/Build Signals
Build coverage is via the kernel PHY driver build for Amlogic. Runtime signals include successful probe, successful analog PHY init/configure/power-on, valid DSI output, and no regmap/reset errors during MIPI mode changes.
