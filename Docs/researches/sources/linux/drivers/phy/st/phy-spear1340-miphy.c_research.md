# Research: sources/linux/drivers/phy/st/phy-spear1340-miphy.c

## Purpose
This driver exposes the SPEAr1340 MIPHY block for SATA or PCIe use. It programs misc syscon registers for protocol selection, clock/reset enables, SATA power-domain control, and basic suspend/resume behavior.

## Important APIs/Data Structures
`struct spear1340_miphy_priv` stores selected `SATA` or `PCIE` mode, misc regmap, and generic PHY pointer. `spear1340_miphy_ops` provides `.init` and `.exit`; `spear1340_miphy_pm_ops` reinitializes SATA around system sleep.

## Control Flow
Probe obtains the `misc` syscon regmap, creates a PHY, and registers custom xlate. Xlate records mode from the phandle argument. Init calls SATA or PCIe setup: SATA enables SATA config, PLL ratio, power domain, waits, and deasserts controller reset; PCIe writes PCIe PLL/config bits. Exit reverses the selected configuration. Suspend/resume only handles SATA mode.

## Dependencies
The driver depends on syscon/regmap, generic PHY, platform/OF, and sleep delays for SATA power/reset stabilization.

## Integration Points
The compatible is `st,spear1340-miphy`. SATA and PCIe controllers request the same provider with a mode argument. The misc syscon is the only hardware-control interface.

## Risks
The selected mode is a single mutable field, so multiple consumers with different modes can conflict. SATA sequencing uses fixed 20 ms sleeps rather than polling hardware status. PCIe suspend/resume has no explicit handling.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_ST_SPEAR1340_MIPHY`. Runtime signals include correct syscon bits after SATA/PCIe init, SATA power-domain behavior across suspend/resume, and clean provider errors for invalid phandle modes.
