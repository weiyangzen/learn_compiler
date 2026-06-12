# Research: sources/linux/drivers/net/ethernet/broadcom/genet/bcmmii.c

## Purpose

`bcmmii.c` contains the GENET driver's PHY, MDIO, and MAC link-configuration support. It creates the child UniMAC MDIO platform device, parses PHY interface information from firmware, attaches the netdev to a PHY, configures the GENET port mux/RGMII block, updates UniMAC speed/duplex/pause state on link changes, and controls internal PHY power.

## Important APIs/data structures

- `bcmgenet_mii_init()` registers the MDIO child device and initializes firmware-described PHY state.
- `bcmgenet_mii_exit()` unregisters fixed links, drops PHY node references, and unregisters the child MDIO device.
- `bcmgenet_mii_probe()` attaches the net_device to a PHY through OF, ACPI, or preexisting phydev paths, then configures the MAC/port mux.
- `bcmgenet_mii_config()` selects SYS port mode and EXT RGMII/OOB bits for internal PHY, MoCA, MII, reverse MII, and RGMII delay modes.
- `bcmgenet_mii_setup()` is the PHY link adjustment callback that updates MAC speed/duplex/pause state and EEE.
- `bcmgenet_phy_pause_set()` updates PHY advertised pause bits and reapplies MAC pause state if link is active.
- `bcmgenet_phy_power_set()` powers internal GPHY/EPHY-related blocks up or down using EXT registers.
- `bcmgenet_mii_register()` creates a `UNIMAC_MDIO_DRV_NAME` platform device with resources pointing at the GENET UniMAC MDIO command registers.

## Control flow

- `bcmgenet_mii_init()` first calls `bcmgenet_mii_register()` to expose the MDIO controller, then calls `bcmgenet_mii_bus_init()` to parse OF or ACPI PHY interface details.
- OF initialization fetches `phy-handle`, registers fixed links when needed, reads the `phy-mode`, marks internal PHYs before probing, and initializes MoCA fixed PHY link state down.
- Probe chooses PHY flags, applies a Broadcom RGMII delay-mode compatibility quirk, connects to the PHY using OF, ACPI-discovered UniMAC bus, or existing phydev, calls `bcmgenet_mii_config()`, assigns internal PHY MAC interrupts where usable, marks MAC-managed PHY PM, and enables EEE support on non-v1 hardware.
- Link setup configures UniMAC only when link is up; otherwise it clears `RGMII_LINK`. On link-up it computes speed bits, half/full duplex, autoneg/manual pause suppression bits, sets EXT link state, clears UniMAC software reset if necessary, enables TX/RX, and prints PHY status.
- Internal PHY power-up/down sequences write EXT GPHY control bits with millisecond/microsecond delays to satisfy hardware timing.

## Dependencies

- GENET private state, register accessors, hardware flags, and UniMAC command bits from `bcmgenet.h`.
- PHYLIB, fixed PHY, OF MDIO, OF net, ACPI, and Broadcom PHY flag definitions.
- `mdio-bcm-unimac` platform data (`struct unimac_mdio_pdata`) and driver name.
- Linux platform resource APIs for constructing the MDIO child device from the parent MMIO resource.
- Clock pointer from `priv->clk` is passed to the child MDIO device for transfers.

## Integration points

- `bcmgenet.c` calls `bcmgenet_mii_init()` during probe, `bcmgenet_mii_probe()` during open, `bcmgenet_mii_exit()` during remove, `bcmgenet_mii_config()` during resume, and `bcmgenet_phy_pause_set()` from ethtool pause/open paths.
- `bcmgenet_mii_setup()` is registered as the PHY adjust-link callback via `of_phy_connect()` or `phy_connect_direct()`.
- `bcmgenet_mii_wait()` integrates MDIO interrupt wakeups from IRQ0 with the UniMAC MDIO child driver's wait callback.
- Internal PHY power controls are called from main power-up/power-down and open/probe sequencing.
- MoCA fixed-link handling integrates with fixed PHY link update callbacks and GENET mode-link status.

## Risks

- PHY interface interpretation includes an explicit compatibility quirk that swaps RGMII delay meanings for dedicated PHY drivers. Changing it can regress deployed device trees.
- `bcmgenet_mii_config()` locks the PHY while programming RGMII/OOB bits; other link-state paths must preserve this ordering.
- Internal PHY power sequencing is hardware-version dependent and delay-sensitive.
- MDIO child registration computes resources from the parent MMIO resource plus UniMAC offsets; incorrect offsets or platform IDs break PHY discovery.
- Error paths must unregister fixed PHYs, put OF nodes, and unregister the child platform device without double-freeing when initialization is partial.

## Test/build signals

- Build with OF, ACPI, PHYLIB, fixed PHY, OF_MDIO, and `mdio-bcm-unimac` support.
- Firmware coverage should include internal PHY, external MII, reverse MII, RGMII, RGMII_TXID/RXID, MoCA, fixed-link, and ACPI-described devices.
- Runtime checks: MDIO bus appears, PHY attaches, link up/down callbacks update speed/duplex/pause, EEE can be enabled, ethtool pause settings renegotiate, and internal PHY power cycles across open/close and suspend/resume.
- Regression signals include missing PHY, wrong RGMII delay behavior, 10 Mbps internal PHY interrupt fallback on GENETv5, and broken fixed-link/MoCA link status.
