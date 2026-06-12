# Research: sources/linux/drivers/phy/freescale/phy-fsl-imx8qm-lvds-phy.c

## Purpose
This driver exposes the i.MX8QM Mixel LVDS PHY channels as two Generic PHY instances. It programs shared syscon registers for LVDS bit width, clock rate range, channel enable, and power state while validating master/slave channel configurations.

## Important APIs/Data Structures
`struct mixel_lvds_phy` stores a PHY handle, cached `phy_configure_opts_lvds`, and channel ID. `struct mixel_lvds_phy_priv` stores the shared regmap, lock, reference clock, and two channel objects. `mixel_lvds_phy_ops` implements init, power on/off, configure, and validate. Register operations use `PHY_CTRL`, `PHY_STATUS`, `REG_SET`, `REG_CLR`, `CH_EN()`, `M()`, `NB`, `PD`, and reset/init masks.

## Control Flow
Probe gets the parent syscon regmap, obtains the reference clock, enables runtime PM, performs a POR reset, creates two PHY channels, and registers a custom one-argument xlate. Validate requires `PHY_MODE_LVDS`, accepts only 7 or 10 bits per lane/DCLK cycle, 3 or 4 lanes, and a clock in the supported range; it caches each channel's configuration and checks slave settings against the companion master. Configure sets the reference clock rate. Power-on ignores slave calls, enables the reference clock for the master, programs bit-width and clock-range fields, enables one or both channels depending on companion slave status, and polls `PHY_STATUS` for PLL lock. Power-off mirrors this by disabling channel bits and the reference clock.

## Dependencies
The driver depends on Generic PHY LVDS options, syscon/regmap, the clock framework, runtime PM, and OF platform probing. The compatible string is `fsl,imx8qm-lvds-phy`.

## Integration Points
Display bridge or encoder drivers request channel 0 or 1 using the PHY provider and pass LVDS configuration through Generic PHY configure/validate calls. Device tree must place the PHY below a syscon parent because probe uses `syscon_node_to_regmap(dev->of_node->parent)`.

## Risks
Slave validation assumes the master configuration was cached first; reversed call order returns mismatch or "master PHY is not found". The PLL-lock poll treats any nonzero `PHY_STATUS` as locked, which depends on the register's semantics. Probe failure after runtime PM enable jumps to cleanup, but failure in the initial POR reset returns directly without disabling runtime PM. Shared register programming is mutex-protected, but invalid consumer sequencing can still leave stale cached configurations.

## Test/Build Signals
Build coverage needs Generic PHY LVDS option support and syscon/regmap headers. Runtime signals include successful parent regmap lookup, reference-clock rate setting, no "failed to get PHY lock" errors, and correct dual-channel behavior when one channel is configured as slave.
