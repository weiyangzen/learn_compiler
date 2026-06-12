# Research: sources/linux/include/linux/sungem_phy.h

## Purpose
Defines the legacy Sun GEM Ethernet MII/GII PHY abstraction and PHY-specific register constants used by the sungem network driver.

## Important APIs/data structures
`struct mii_phy_ops`, `struct mii_phy_def`, and `struct mii_phy` model PHY operations, static PHY definitions, and per-device state. `sungem_phy_probe()` discovers and initializes a PHY. Numerous `MII_BCM*`, `MII_1000BASETCONTROL`, and `MII_M1011_*` constants describe Broadcom and Marvell register bits.

## Control flow
The host driver fills device and MDIO callbacks, calls `sungem_phy_probe()`, then uses the selected operation table to initialize, suspend, configure autonegotiation or forced speed, poll link, read link state, and enable fiber modes.

## Dependencies
Depends on network device objects, MDIO read/write callbacks, ethtool-supported feature bits, and hardware-specific MII register definitions.

## Integration points
Integrated by the Sun GEM Ethernet driver and its PHY handling paths for copper, fiber, GBIC, SGMII, and unknown BCM54xx modes.

## Risks
Incorrect register constants or mode selection can break link negotiation, pause reporting, duplex detection, or low-power transitions. MDIO callbacks must be valid before probing.

## Test/build signals
Build coverage of the sungem driver, link up/down tests on supported hardware, ethtool advertisement checks, suspend/resume, and MDIO error-path logging are useful signals.
