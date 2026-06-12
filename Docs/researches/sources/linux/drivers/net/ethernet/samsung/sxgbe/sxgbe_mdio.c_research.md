# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_mdio.c

## Purpose
- Implements the SXGBE MDIO/MII bus driver used to access attached PHY devices through the controller's SMA/MDIO register block.
- Provides both Clause 22 and Clause 45 read/write callbacks and registers/unregisters the bus with the Linux MDIO subsystem.

## Important APIs/Data Structures
- `sxgbe_mdio_register()` allocates a `struct mii_bus`, assigns C22/C45 callbacks, sets the bus id, parent, private netdev pointer, and PHY mask, registers it, scans discovered PHYs, assigns probed IRQs, and stores it in `priv->mii`.
- `sxgbe_mdio_unregister()` unregisters and frees the bus if present.
- `sxgbe_mdio_read_c22()`, `sxgbe_mdio_write_c22()`, `sxgbe_mdio_read_c45()`, and `sxgbe_mdio_write_c45()` are MDIO subsystem callbacks.
- `sxgbe_mdio_access_c22()` and `sxgbe_mdio_access_c45()` wrap busy waits, address programming, command launch, and completion polling.
- `sxgbe_mdio_busy_wait()` polls the data register's `SXGBE_MII_BUSY` bit for up to three seconds.

## Control Flow
- Main probe calls `sxgbe_mdio_register()` after the SXGBE hardware operation table and clock-derived CSR divider are initialized.
- For each MDIO operation, the driver waits for idle, writes the address register, writes command/data fields with `SXGBE_MII_BUSY`, then waits again for completion.
- Clause 22 access writes `SXGBE_MDIO_CLAUSE22_PORT_REG` and rejects PHY addresses >= 4 because only ports 0-3 support C22.
- Clause 45 access programs device address, PHY address, and 16-bit register address before issuing the command.
- After bus registration, the code scans all PHY addresses, optionally applies a probed PHY IRQ, fills an unspecified `plat->phy_addr`, logs discovered PHYs, and fails probe if none are found.

## Dependencies
- Uses Linux MDIO/PHY interfaces: `mdiobus_alloc()`, `mdiobus_register()`, `mdiobus_get_phy()`, `mdiobus_unregister()`, and `phydev_name()`.
- Depends on `struct sxgbe_priv_data`, `struct sxgbe_mdio_bus_data`, and `struct mii_regs` from SXGBE common/platform definitions.
- Uses `sxgbe_reg.h` for MDIO register offsets and the controller I/O base in `priv->ioaddr`.

## Integration Points
- `sxgbe_drv_probe()` invokes registration and `sxgbe_drv_remove()` invokes unregistration; `sxgbe_init_phy()` later connects to the bus id created here.
- Platform/DT data supplies `plat->bus_id`, `phy_mask`, optional IRQ list, optional probed PHY IRQ, and default `phy_addr`.
- The MDIO command formatting depends on `priv->clk_csr`, which is derived from the SXGBE clock or platform data in the main driver.

## Risks
- The three-second busy wait is long for a register access path and can stall probe or PHY operations when hardware is wedged.
- Clause 22 access rejects PHY addresses >= 4, so board descriptions with C22 PHYs outside ports 0-3 will not work.
- `sxgbe_mdio_register()` assumes `priv->plat->mdio_bus_data` is valid; platform setup must allocate it before main probe reaches MDIO registration.
- PHY discovery failure aborts netdev probe even if a fixed-link or non-MDIO deployment were desired; this file only supports discovered MDIO PHYs.

## Test/Build Signals
- Successful probe logs each discovered PHY with ID, address, IRQ mode, PHY device name, and active marker.
- Failure logs include `mii bus allocation failed`, `mdiobus register failed`, and `PHY not found`.
- Runtime validation includes successful `phy_connect()` from the main driver and working `SIOCGMIIREG`/`SIOCSMIIREG` ioctl paths through PHYLIB.
