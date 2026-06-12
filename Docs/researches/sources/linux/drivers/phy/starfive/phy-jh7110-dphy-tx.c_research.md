# Research: sources/linux/drivers/phy/starfive/phy-jh7110-dphy-tx.c

## Purpose
This driver implements the StarFive JH7110 MIPI D-PHY TX provider. It selects PLL/timing register values from a bitrate table, configures lane swaps, manages reset and escape clock, and exposes validate/configure/init/power operations.

## Important APIs/Data Structures
`struct stf_dphy_config` is the central bitrate-to-register table for PLL feedback and HS timing values. `struct stf_dphy_info` stores lane mapping. `struct stf_dphy` holds MMIO, `txesc` clock, `sys` reset, cached MIPI config, PHY, and match data. `stf_dphy_ops` includes `.power_on`, `.power_off`, `.init`, `.exit`, `.configure`, and `.validate`.

## Control Flow
Probe maps MMIO, enables runtime PM, gets `txesc` clock and `sys` reset, creates the PHY, and registers a simple provider. Validate only accepts `PHY_MODE_MIPI_DPHY`. Configure rounds HS clock rate up to a 10 MHz boundary, picks a table entry, writes refclk, termination, lane, PLL, and timing registers. Init asserts hardware reset, writes readiness/timing defaults, enables `txesc`, and deasserts reset. Exit reverses reset/clock and clears hardware reset. Power on/off wrap runtime PM.

## Dependencies
The driver uses generic PHY, MIPI D-PHY options, platform MMIO, clk, reset, runtime PM, and polling helpers.

## Integration Points
The compatible is `starfive,jh7110-dphy-tx`. DSI/display controllers consume it and pass MIPI D-PHY timing through `phy_configure()`.

## Risks
If a requested bitrate is not exactly in the table after alignment, index 0 is used, which can badly misconfigure higher-rate links. Init does not disable `txesc_clk` if reset deassertion fails. Hardware reset polling logs an error message with confusing wording on timeout.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_STARFIVE_JH7110_DPHY_TX`. Runtime signals include validate rejecting non-MIPI modes, PLL lock polling success, and working display link at supported HS clock rates.
