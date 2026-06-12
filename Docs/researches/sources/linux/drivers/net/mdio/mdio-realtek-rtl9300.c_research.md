# Research: sources/linux/drivers/net/mdio/mdio-realtek-rtl9300.c

## Purpose
Implements MDIO access for Realtek RTL9300-family switch SoCs where PHY access is abstracted through switch ports and SMI interfaces rather than direct MDIO bus wires.

## Important APIs/Data Structures
`struct rtl9300_mdio_priv` stores the parent syscon regmap, hardware lock, valid port bitmap, per-port SMI bus/address maps, C45 mode per SMI bus, and up to four `mii_bus` pointers. `struct rtl9300_mdio_chan` ties each registered bus to an SMI bus number.

## Control Flow
Probe obtains the parent regmap, maps switch ports by parsing the sibling `ethernet-ports` node and each port's `phy-handle`, creates one `mii_bus` per child MDIO node, selects C22 or C45 callbacks based on child PHY compatibles, then programs switch SMI address/polling/global control registers. Read/write callbacks map PHY ID back to a switch port, lock hardware access, wait for command idle, program control/data/MMD registers, trigger read or write, poll completion, and return data or errors.

## Dependencies
Depends on syscon/regmap, OF/fwnode parsing, PHYLIB, mutexes, bitmaps, and MDIO register definitions.

## Integration Points
Matched by `realtek,rtl9301-mdio`. It integrates the MDIO controller node with sibling switch `ethernet-ports` topology, so PHY phandles determine port-to-SMI mapping.

## Risks
Firmware topology must be consistent: duplicate/invalid ports, SMI buses, or missing `phy-handle` mappings break registration or access. A single SMI bus cannot mix C22 and C45 PHYs. All hardware access is serialized by a mutex and depends on command idle polling.

## Test/Build Signals
Build under `CONFIG_MDIO_REALTEK_RTL9300`. Runtime signals include successful port map creation, bus registration for each child node, correct SMI register programming, C22/C45 PHY operations, and `-ENXIO` on hardware write failure bits.
