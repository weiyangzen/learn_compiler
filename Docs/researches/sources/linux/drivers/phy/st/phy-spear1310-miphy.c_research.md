# Research: sources/linux/drivers/phy/st/phy-spear1310-miphy.c

## Purpose
This driver exposes the SPEAr1310 MIPHY block for PCIe/SATA selection, with implemented runtime configuration for PCIe mode. It programs SoC misc syscon registers to select the requested PHY instance and enable PCIe clocks/reset bits.

## Important APIs/Data Structures
`struct spear1310_miphy_priv` stores the PHY instance ID, selected mode, misc regmap, and generic PHY pointer. `enum spear1310_miphy_mode` defines `SATA` and `PCIE`. `spear1310_miphy_ops` exposes `.init` and `.exit`.

## Control Flow
Probe gets the `misc` syscon regmap, reads `phy-id`, creates the PHY, and registers a custom xlate provider. Xlate records the requested mode from the phandle argument. Init dispatches to PCIe setup only when mode is `PCIE`; exit clears PCIe setup when mode is `PCIE`. SATA mode is accepted by xlate but has no init/exit programming in this file.

## Dependencies
The driver depends on syscon/regmap, OF, platform devices, and generic PHY. It relies on SPEAr1310 misc register definitions for PCIe/SATA configuration.

## Integration Points
The compatible is `st,spear1310-miphy`. Device tree provides `misc`, `phy-id`, and a one-cell PHY argument selecting SATA or PCIe. PCIe controller consumers rely on this driver to program `SPEAR1310_PCIE_SATA_CFG` and `SPEAR1310_PCIE_MIPHY_CFG_1`.

## Risks
SATA mode is validated but not configured, which may be intentional if SATA is handled elsewhere but is surprising for a "PCIe and SATA" PHY. Invalid `phy-id` values fail only at PCIe init time. Mode is stored globally per provider, so conflicting consumers can overwrite it.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_ST_SPEAR1310_MIPHY`. Runtime validation should include correct syscon writes for each `phy-id` in PCIe mode and provider errors for bad phandle arguments.
