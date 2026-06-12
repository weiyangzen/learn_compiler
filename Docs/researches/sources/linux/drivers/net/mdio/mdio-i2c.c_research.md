# Research: sources/linux/drivers/net/mdio/mdio-i2c.c

## Purpose
Implements a library that exposes PHYs reachable over I2C, especially SFP module PHYs, as an MDIO `mii_bus`.

## Important APIs/Data Structures
Exports `mdio_i2c_alloc(parent, i2c, protocol)`. It provides default C22/C45 I2C transfers, SMBus-byte fallback for Marvell C22 mode, and RollBall SFP-specific C45 access helpers using page/password/command registers.

## Control Flow
Allocation checks adapter functionality, allocates a bus, stores the I2C adapter in `bus->priv`, and chooses callbacks based on protocol and available I2C capabilities. Default transfers map PHY IDs to I2C addresses `phy_id + 0x40` while blocking SFP EEPROM addresses. RollBall mode unlocks the module, switches to page 3 for each command under an I2C segment lock, issues read/write commands, and polls for command completion.

## Dependencies
Depends on I2C core, SFP register definitions, PHYLIB, and `linux/mdio/mdio-i2c.h` protocol enums.

## Integration Points
Used by SFP or module drivers that need to surface I2C-attached PHYs to PHYLIB. It returns an unregistered `mii_bus` for the caller to register and own.

## Risks
SFP EEPROM address exclusion is critical to avoid corrupting EEPROM access. RollBall page switching must restore the original page even after transfer errors. SMBus fallback reads/writes 16-bit values as two byte-data operations under a lock.

## Test/Build Signals
Build under `CONFIG_MDIO_I2C`. Runtime signals include valid MDIO reads over I2C, rejection of PHY IDs 16/17, RollBall initialization with password write, timeout behavior while polling command done, and caller-managed bus registration/free.
