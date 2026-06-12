# Research: sources/linux/drivers/net/ethernet/freescale/fec_mpc52xx_phy.c

## Purpose

`fec_mpc52xx_phy.c` implements the MPC52xx FEC MDIO bus platform driver. It maps the FEC register block, creates an `mii_bus`, provides Clause 22 read/write callbacks using the FEC MII management register, registers PHY devices from device tree, and exports the platform driver for the main MPC52xx FEC module to register first.

## Important APIs/data structures

- `struct mpc52xx_fec_mdio_priv` stores the mapped `struct mpc52xx_fec __iomem *regs` used by MDIO transfers.
- `mpc52xx_fec_mdio_transfer()` is the shared read/write helper. It fills PHY address and register address fields, clears `FEC_IEVENT_MII`, writes `mii_data`, waits for MII completion, and returns read data or timeout.
- `mpc52xx_fec_mdio_read()` and `mpc52xx_fec_mdio_write()` are assigned to `mii_bus->read` and `mii_bus->write`.
- `mpc52xx_fec_mdio_probe()` allocates the bus/private data, maps registers, sets bus id/parent/private pointer, programs `mii_speed`, and calls `of_mdiobus_register()`.
- `mpc52xx_fec_mdio_remove()` unregisters and frees the bus, unmaps registers, and frees private data.

## Control flow

- Probe obtains the OF memory resource, maps it, builds the Linux MDIO bus object, programs MDC speed from `mpc5xxx_get_bus_frequency()`, and registers child PHYs from the same OF node.
- Read/write operations go through `mpc52xx_fec_mdio_transfer()`: compose `FEC_MII_READ_FRAME` or `FEC_MII_WRITE_FRAME`, add address fields, clear completion, start the transaction, poll up to three sleep intervals for `FEC_IEVENT_MII`, then return data or `-ETIMEDOUT`.
- Remove reverses probe allocation and registration in a straightforward order.

## Dependencies

- Includes Linux MDIO/phylib, OF address/MDIO, platform device, allocation, and netdevice headers.
- Uses MPC52xx bus-frequency helper from `<asm/mpc52xx.h>`.
- Includes `fec_mpc52xx.h` for register layout and MII bit definitions.

## Integration points

- OF compatibles: `"fsl,mpc5200b-mdio"`, `"fsl,mpc5200-mdio"`, and `"mpc5200b-fec-phy"`.
- Exports `mpc52xx_fec_mdio_driver` with `EXPORT_SYMBOL_GPL`; `fec_mpc52xx.c` conditionally registers it before the MAC driver so PHYs are available for MAC open.
- Shares the same FEC MMIO register block definition as the MAC driver but limits itself to MII speed/data/event registers.

## Risks

- The transfer timeout is coarse and small (`tries = 3` with `msleep(1)`), so slow or clock-misconfigured MDIO can return `-ETIMEDOUT`.
- Probe error handling jumps to `out_free` for both private allocation and resource parse failures; because `priv` may be `NULL`, `kfree(priv)` is safe, but mapped resources must only be cleaned after successful map.
- The MDIO code uses `out_be32`/`in_be32`; it is specific to the big-endian MPC52xx register interface.
- The main MAC interrupt handler masks out MII events; if that behavior changes, MDIO completion signaling could be disturbed.

## Test/build signals

- Build signal: `fec_mpc52xx.c` can link the exported `mpc52xx_fec_mdio_driver` when `CONFIG_FEC_MPC52xx_MDIO` is enabled.
- Probe signal: `of_mdiobus_register()` succeeds and PHY devices appear on the created `"mpc52xx MII bus"`.
- Runtime signal: MDIO reads return register values rather than `-ETIMEDOUT`; PHY attach in `mpc52xx_fec_open()` succeeds for `phy-handle` users.
