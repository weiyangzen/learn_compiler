# Research: sources/linux/drivers/net/dsa/microchip/ksz8863_smi.c

## Purpose
This file is the Serial Management Interface front end for Microchip KSZ8863 and KSZ8873 switches. It adapts the chips' MDIO-like SMI frame format into regmap buses and registers the device with the common KSZ DSA driver.

## Important APIs/Data Structures
- `SMI_KSZ88XX_READ_PHY` marks SMI read transactions in the PHY address field.
- `ksz8863_mdio_read()` and `ksz8863_mdio_write()` implement byte-oriented regmap access using `__mdiobus_read()` and `__mdiobus_write()` under nested MDIO locking.
- `regmap_smi[]` defines 8-, 16-, and 32-bit regmap bus variants, with big-endian defaults for wider values.
- `ksz8863_regmap_config[]` defines matching regmap configurations with 8-bit registers, 24 pad bits, no cache, and common KSZ regmap locks.
- `ksz8863_smi_probe()` allocates a `ksz_device`, initializes all regmaps, applies platform data, and calls `ksz_switch_register()`.
- Device-tree matches select `ksz_switch_chips[KSZ88X3]` for `"microchip,ksz8863"` and `"microchip,ksz8873"`.

## Control Flow
The MDIO driver is registered with `mdio_module_driver()`. Probe allocates common KSZ state with the MDIO device as private bus context, obtains chip data from OF match data, initializes three regmaps, optionally records platform data, registers the switch through the common layer, and stores driver data. Remove calls `ksz_switch_remove()`. Shutdown calls `dsa_switch_shutdown()` and clears driver data.

## Dependencies
The file depends on MDIO devices, regmap custom bus support, common KSZ locking and registration helpers, OF/device match data, and the KSZ8 operation declarations.

## Integration Points
This is the transport glue that lets KSZ8863/KSZ8873 use the common KSZ DSA stack and KSZ8 implementation. Its regmaps feed `ksz_common` low-level accessors, while chip data supplies valid register access tables and operation callbacks.

## Risks
SMI read/write addressing packs register bits into PHY address and register fields; an incorrect translation breaks all register access. Multi-byte regmap writes assume the first four bytes carry the register address followed by values. Locking must nest safely with MDIO. Regcache is disabled, so all operations hit hardware.

## Test/Build Signals
Build with `CONFIG_NET_DSA_MICROCHIP_KSZ8863_SMI`. Runtime signals include successful OF binding, all three regmaps initialized, `ksz_switch_register()` success, DSA switch presence, valid chip register reads over SMI, and clean remove/shutdown paths.
