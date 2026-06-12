# Research: sources/linux/drivers/phy/amlogic/phy-meson-g12a-mipi-dphy-analog.c

## Purpose
This driver programs the Meson G12A MIPI DSI analog D-PHY registers in the parent HHI syscon. It provides the analog companion for a digital MIPI D-PHY or DSI host.

## Important APIs/Data Structures
`struct phy_g12a_mipi_dphy_analog_priv` stores the PHY, HHI regmap, and cached `phy_configure_opts_mipi_dphy`. The ops are `.configure`, `.power_on`, and `.power_off`. The main register interface is `HHI_MIPI_CNTL0`, `HHI_MIPI_CNTL1`, and `HHI_MIPI_CNTL2` with bitfields for reference, bandgap, TX control, and lane enable.

## Control Flow
Probe resolves the parent node into a syscon regmap, creates the generic PHY, and registers a simple OF PHY provider. Configure validates and caches MIPI D-PHY options. Power-on writes reference and TX analog constants, enables bandgap, derives a lane-enable mask from the configured lane count plus clock lane, and updates `HHI_MIPI_CNTL2`. Power-off clears all three HHI MIPI control registers.

## Dependencies
The driver depends on MFD syscon, regmap, generic PHY, OF, and MIPI D-PHY validation. It uses `FIELD_PREP()` for register constants.

## Integration Points
The compatible string is `amlogic,g12a-mipi-dphy-analog`. It is meant to be consumed by a higher-level DSI PHY/host path that supplies the MIPI D-PHY configuration and controls power.

## Risks
If power-on happens before configure, the cached lane count is zero because the structure is not explicitly initialized with a default configuration. Unsupported lane counts silently produce a zero lane mask. All tuning constants are fixed and therefore sensitive to SoC revisions.

## Test/Build Signals
Build requires generic PHY/syscon support. Runtime evidence is successful provider registration, valid HHI regmap lookup, DSI lane activity matching the configured lane count, and display bring-up without analog lane faults.
