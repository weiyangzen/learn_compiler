# Research: sources/linux/drivers/net/dsa/mv88e6xxx/phy.h

## Purpose
`phy.h` declares mv88e6xxx PHY access helpers and defines the Marvell PHY page register constants used for paged copper/fiber register access.

## Important APIs/data structures
The header defines `MV88E6XXX_PHY_PAGE` and `MV88E6XXX_PHY_PAGE_COPPER`. It declares direct 6165 PHY read/write, PPU-protected 6185 read/write, generic Clause 22 and Clause 45 accessors, paged read/write helpers, and PHY lifecycle/setup functions.

## Control flow
The header has no executable flow. Its prototypes separate generic PHY callers from chip-generation-specific access implementations selected through `chip->info->ops`.

## Dependencies
Consumers need declarations for `struct mv88e6xxx_chip`, `struct mii_bus`, and `u16` from the surrounding driver headers. The implementation in `phy.c` uses Linux MDIO and timer/workqueue APIs.

## Integration points
`phy.c` implements the declarations. `pcs-639x.c` includes this header while working with SERDES/PHY-related definitions. Chip operation tables point to the declared PHY access implementations.

## Risks
The include guard comment lacks a space but is functionally harmless. API drift between this header, `phy.c`, and chip ops tables would break PHY/MDIO support. The page constants are shared by paged helpers and must match Marvell PHY register layout.

## Test/build signals
Build signals are successful compilation of PHY users and chip ops initializers. Runtime signals are generic and PPU-protected PHY access working through the declared APIs.
