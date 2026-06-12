# Research: sources/linux/drivers/net/phy/xilinx_gmii2rgmii.c

## Purpose
This file implements an MDIO driver for the Xilinx GMII-to-RGMII converter. It wraps the attached PHY driver so that link-status and loopback operations also program the converter speed bits.

## Important APIs and data structures
`struct gmii2rgmii` stores the attached PHY device, original PHY driver, copied wrapper PHY driver, converter MDIO device, and related state.

Important functions are `xgmiitorgmii_probe()`, `xgmiitorgmii_configure()`, `xgmiitorgmii_read_status()`, and `xgmiitorgmii_set_loopback()`.

## Control flow
Probe allocates private state, enables an optional converter clock, parses `phy-handle`, locates the attached PHY with `of_phy_find_device()`, defers if the PHY or its driver is not ready, copies the original PHY driver, replaces `read_status` and `set_loopback` with wrapper callbacks, stores private data on the attached PHY MDIO device, and points the PHY at the wrapper driver.

The wrapper `read_status` calls the original driver's `read_status` if available or `genphy_read_status()`, then programs `XILINX_GMII2RGMII_REG` according to `phydev->speed`. The loopback wrapper similarly delegates to the original callback or generic loopback, then reprograms converter speed.

## Dependencies
The file depends on MDIO driver infrastructure, phylib, device tree MDIO helpers, optional clocks, MII speed bit definitions, and module macros.

## Integration points
It binds to `xlnx,gmii-to-rgmii-1.0` device-tree nodes as an MDIO device. It integrates with the attached PHY by dynamically wrapping its `struct phy_driver`, so MAC and phylib users still interact with the normal PHY while the converter shadows speed changes.

## Risks
Replacing `phy_dev->drv` with a copied driver is invasive and depends on the original driver remaining valid. Probe must defer until the attached PHY and driver are ready. The driver does not show a remove path restoring the original PHY driver in this file. Converter speed programming assumes 1000, 100, or 10 Mbps only.

## Test and build signals
Build signals are successful compilation with OF MDIO, clocks, and phylib. Runtime signals include successful device-tree binding, no probe before attached PHY readiness, converter register changes when link speed changes, loopback still working through original driver behavior, and correct optional clock handling.
