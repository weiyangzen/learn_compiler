# Research: sources/linux/drivers/net/phy/swphy.c

## Purpose
This file provides software PHY register emulation for fixed PHY status. It converts `struct fixed_phy_status` into Clause 22 MII register values so generic PHY consumers can read consistent link, speed, duplex, pause, and 1000BASE-T capability state without real PHY hardware.

## Important APIs and data structures
`struct swmii_regs` stores the BMSR, LPA, 1000BASE-T LPA, and extended-status bits contributed by a speed or duplex choice. The `speed[]` and `duplex[]` tables are bitwise combined to form the final emulated register state.

Exported APIs are `swphy_validate_state()` and `swphy_read_reg()`. `swphy_decode_speed()` maps numeric speeds 10, 100, and 1000 to table indices.

## Control flow
Validation only checks speed when the fixed link is up; unsupported speeds emit a warning and return `-EINVAL`.

`swphy_read_reg()` rejects register numbers above `MII_REGS_NUM`, decodes speed and duplex, initializes BMSR as autoneg-capable, adds speed/duplex capabilities from the tables, and if link is up adds link/autoneg-complete plus LPA, 1000BASE-T LPA, and pause bits. It returns values for BMCR, BMSR, PHY IDs, LPA, STAT1000, and ESTATUS. Clause 45-over-Clause 22 MMD control/data reads return an error, and unknown registers return `0xffff`.

## Dependencies
The file depends on Linux export macros, MII bit definitions, phylib/fixed PHY status definitions, and its own `swphy.h` declarations.

## Integration points
Fixed PHY code can call these helpers to validate a fixed-link description and emulate register reads for generic PHY consumers. The exported symbols allow use from other phylib objects or modules.

## Risks
Only 10/100/1000 Mbps are representable. The code warns and returns zero for unsupported speeds in read paths after validation should have caught them. It intentionally does not emulate Clause 45 through MII MMD registers, so callers expecting those registers must handle errors.

## Test and build signals
Build signals are successful compilation and GPL symbol export. Runtime tests should check fixed-link states for 10/100/1000, half/full duplex, link up/down, pause/asymmetric pause, unsupported speed validation, and MMD control/data read error behavior.
