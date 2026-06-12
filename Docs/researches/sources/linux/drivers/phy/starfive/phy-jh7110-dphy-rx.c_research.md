# Research: sources/linux/drivers/phy/starfive/phy-jh7110-dphy-rx.c

## Purpose
This file implements the StarFive JH7110 MIPI D-PHY RX provider. It configures lane enable/swap and pre-counter registers for receive use and manages clocks, reset, regulator, and runtime PM during power transitions.

## Important APIs/Data Structures
`struct stf_dphy_info` stores the physical-to-logical lane mapping table. `struct stf_dphy` stores device, MMIO registers, `cfg/ref/tx` clocks, reset array, `mipi_0p9` regulator, PHY, and match data. `stf_dphy_ops` exposes `.configure`, `.power_on`, and `.power_off`.

## Control Flow
Probe maps MMIO, gets three clocks, reset array, regulator, creates the PHY, enables runtime PM, and registers a simple provider. Power-on resumes runtime PM, enables the regulator, sets fixed clock rates, and deasserts resets. Configure writes lane enable, lane-swap, and pre-counter values based on match data. Power-off asserts reset, disables the regulator, and drops runtime PM.

## Dependencies
The driver uses clk, reset, regulator, runtime PM, platform MMIO, generic PHY, and MIPI D-PHY framework selection through Kconfig.

## Integration Points
The compatible is `starfive,jh7110-dphy-rx`. Camera or CSI receiver users consume the simple PHY and call configure/power operations.

## Risks
Clock rate setting return values are ignored during power-on, so unsupported rates may not abort setup. Runtime PM is enabled but no explicit remove-time disable appears in this file. Lane maps are fixed in match data rather than DT-configurable.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_STARFIVE_JH7110_DPHY_RX`. Runtime signals include successful regulator and clock acquisition, register writes during configure, and valid MIPI RX operation after power-on.
