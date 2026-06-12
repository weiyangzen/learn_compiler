# Research: sources/linux/drivers/net/mdio/mdio-mux-bcm6368.c

## Purpose
Provides a Broadcom BCM6368 MDIO mux bus controller with a simple external/internal selection flag.

## Important APIs/Data Structures
`struct bcm6368_mdiomux_desc` stores mux handle, MMIO base, device, parent bus, and current `ext_phy` flag. It implements C22 parent bus read/write callbacks and a switch function.

## Control Flow
Probe maps integrated registers, allocates and registers a parent MDIO bus, initializes child mux buses with `mdio_mux_init`, and stores driver data. The switch callback records the desired child into `ext_phy`. Reads/writes clear the control register, compose read/write command bits plus PHY/register and optional external flag, wait 50 us, and return/read data.

## Dependencies
Depends on MDIO mux core, OF MDIO, platform MMIO, raw accessors, and PHYLIB.

## Integration Points
Matched by `brcm,bcm6368-mdio-mux`. Child bus `reg` values directly control whether the external PHY bit is asserted.

## Risks
The driver uses fixed delays instead of status polling. It exposes only C22 operations. The `phy_mask` setting limits scan behavior and must match hardware wiring.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX_BCM6368`. Runtime signals include child bus creation, correct external flag selection, PHY reads from both mux positions, and clean `mdio_mux_uninit` on remove.
