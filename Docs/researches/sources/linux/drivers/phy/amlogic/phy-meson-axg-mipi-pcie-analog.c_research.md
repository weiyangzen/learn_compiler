# Research: sources/linux/drivers/phy/amlogic/phy-meson-axg-mipi-pcie-analog.c

## Purpose
This driver controls the shared AXG MIPI/PCIe analog PHY registers in the HHI syscon space. In this file it mainly supports DSI analog bandgap and lane enable programming for MIPI D-PHY use.

## Important APIs/Data Structures
`struct phy_axg_mipi_pcie_analog_priv` stores the generic PHY, HHI regmap, flags for DSI configuration/enabled/powered state, and cached MIPI D-PHY configuration. Helper functions split bandgap enable/disable and DSI analog enable/disable. The PHY ops implement `.configure`, `.power_on`, and `.power_off`.

## Control Flow
Probe obtains the parent device node, converts it to an HHI syscon regmap, creates the PHY, stores driver data, and registers `of_phy_simple_xlate`. Configure validates MIPI D-PHY options, caches them, marks DSI configured, and if already powered performs a disable, short sleep, and re-enable so lane programming follows the new lane count. Power-on enables bandgap/common analog power and, if configured, enables DSI analog lanes. Power-off disables bandgap/common power and disables DSI analog state when active.

## Dependencies
The driver depends on generic PHY, regmap, MFD syscon, OF, and MIPI D-PHY validation. It uses `FIELD_PREP()` against HHI bitfields in `HHI_MIPI_CNTL0..2`.

## Integration Points
The compatible string is `amlogic,axg-mipi-pcie-analog-phy`. It is consumed as a named `analog` PHY by the AXG MIPI D-PHY digital driver and may share register space with PCIe-related analog functions outside this file.

## Risks
The private struct is allocated with `devm_kmalloc()` rather than zeroed allocation, so boolean fields rely on later initialization discipline and may be unsafe if not implicitly cleared elsewhere. Lane enable logic treats unexpected lane counts as zero enabled lanes. Reconfiguration while powered includes only a short `usleep_range(100, 200)`, which may be marginal on slow hardware.

## Test/Build Signals
Build success requires syscon and generic PHY headers. Runtime validation is successful DSI analog bring-up through the digital D-PHY, correct lane count programming, and no HHI regmap lookup failure at probe.
