# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_mdio.c

## Purpose
This file implements the Sunplus MDIO bus adapter used by PHYLIB to read and write external PHY registers through switch/MAC control registers.

## Important APIs/Data Structures
Public functions are `spl2sw_mdio_init()` and `spl2sw_mdio_remove()`. Internal callbacks `spl2sw_mii_read()` and `spl2sw_mii_write()` call `spl2sw_mdio_access()`. The code registers a `struct mii_bus` with `of_mdiobus_register()` and stores it in `comm->mii_bus`.

## Control Flow
Initialization locates the `mdio` child node, allocates a managed MDIO bus, fills bus identity and read/write callbacks, registers it with OF MDIO, and stores the bus pointer. Each access temporarily programs `MAC_EXT_PHY0_ADDR`, writes a command/data register, polls `L2SW_PHY_CNTL_REG1` for completion, restores the external PHY address to 31, and returns read data or status. Removal unregisters the bus.

## Dependencies
It depends on OF MDIO, MDIO bus APIs, MMIO accessors, bitfield helpers, spinlocks, and Sunplus register/field definitions.

## Integration Points
Probe calls `spl2sw_mdio_init()` before parsing per-port PHY handles and connecting PHYs. PHYLIB calls the registered read/write callbacks after the bus is registered.

## Risks
The critical section only covers programming `MAC_FORCE_MODE` and issuing the command; restoring the address happens outside the spinlock. A timeout returns a negative error, while successful reads return upper register bits. The function assumes command completion bits match the command values.

## Test/Build Signals
Runtime signals include successful MDIO child discovery, PHY enumeration, PHY register reads/writes, link negotiation, and no MDIO timeout logs during link changes.
