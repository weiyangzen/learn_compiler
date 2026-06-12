# Research: sources/linux/drivers/net/dsa/b53/b53_mdio.c

## Purpose
This file provides the MDIO/MII-register transport backend for B53 switches. It translates common B53 register operations into accesses through Broadcom pseudo-PHY MII registers, probes compatible MDIO devices, validates Broadcom PHY OUIs, and registers the common B53 DSA switch.

## Important APIs/data structures
`b53_mdio_ops` implements `struct b53_io_ops` for 8/16/32/48/64-bit switch register reads/writes plus PHY register access. `b53_mdio_op` selects the B53 page through `REG_MII_PAGE`, issues an address read/write command through `REG_MII_ADDR`, and polls for operation completion. Probe uses `struct mdio_device`, its `mii_bus`, Broadcom pseudo-PHY address constants, and OF compatible entries.

## Control flow
Probe ignores non-management MDIO addresses so ordinary PHY drivers can bind them. It reads PHY ID registers from address 0, validates known Broadcom OUIs, handles a BCM7445D0 deferral case, allocates a B53 device with `b53_mdio_ops`, initializes `current_page` to force a page write, stores the MDIO bus, then calls `b53_switch_register`. Read operations call `b53_mdio_op` with read, then collect 16-bit data registers into the requested width. Write operations preload data registers, then call `b53_mdio_op` with write. Remove and shutdown forward to common DSA unregister/shutdown helpers.

## Dependencies
The backend depends on MDIO/PHY APIs (`mdiobus_read`, `mdiobus_write_nested`, `mdio_driver`), Broadcom PHY constants, OF matching, DSA, and common B53 headers. It relies on nested MDIO operations because common DSA/PHY paths can already hold MDIO context.

## Integration points
The file integrates with the common B53 library through `b53_switch_alloc` and `b53_switch_register`; all higher-level DSA behavior is implemented by `b53_common.c`. It registers an `mdio_driver` named `bcm53xx` and supplies OF matches for BCM5325/5365/5389/5395/5397/5398/53101/53115/53125/53128/53134.

## Risks
The transport has short polling loops; slow or wedged pseudo-PHY access returns `-EIO`. The page cache in `dev->current_page` must be invalidated after reset or accesses can target the wrong page. Probe OUI filtering may reject unsupported-but-similar hardware. The PHY write path uses `dev->bus` while most register access uses `dev->priv`; these are set to the same bus in probe and must remain coherent.

## Test/build signals
Build signals require MDIO and B53 symbols. Runtime signals include successful OUI detection, no unwanted binding to normal PHY addresses, correct switch detection through common code, and working 8-to-64-bit register reads/writes over the pseudo-PHY data registers.
