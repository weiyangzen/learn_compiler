# Research: sources/linux/drivers/net/dsa/Kconfig

## Purpose
This Kconfig file is the menu entry point for Distributed Switch Architecture switch drivers under `drivers/net/dsa`. It groups all listed DSA switch drivers behind `NET_DSA`, sources family-specific Kconfig files, and declares top-level config symbols for Broadcom SF2, loopback, MediaTek MT7530 variants, Marvell 88E6060, Renesas RZN1 A5PSW, Micrel/Microchip LAN9303 variants, Vitesse VSC73xx variants, KS8995, and Motorcomm YT921X.

## Important APIs/data structures
The important units are Kconfig symbols and their dependency/select relationships. Symbols use `tristate` for module/built-in selection, `depends on` for required subsystems like `SPI`, `I2C`, `HAS_IOMEM`, `OF`, and architecture conditions, `select` for required DSA tag protocols and helper drivers, and `imply` for related optional implementation pieces such as MT7530 MDIO/MMIO and LAN9303 PHY support.

## Control flow
Kconfig parsing enters the `"Distributed Switch Architecture drivers"` menu only when `NET_DSA` is enabled. It then sources subdirectory Kconfig files in a fixed order, including the B53 family first, and exposes each driver option. Enabling a visible driver can automatically select tag protocol support or common core symbols, while invisible/common symbols such as `NET_DSA_SMSC_LAN9303` are selected by concrete bus drivers.

## Dependencies
The file depends on the kernel Kconfig language and on symbols declared elsewhere, including DSA tag protocols, bus subsystems, PHY drivers, PCS drivers, regmap helpers, and architecture symbols. Its sourced files are integration dependencies for subfamilies such as B53, Hirschmann, Microchip, Ocelot, QCA, SJA1105, Realtek, and XRS700x.

## Integration points
This file directly controls which Makefile objects can be reached through config symbols. For this work item, it sources `drivers/net/dsa/b53/Kconfig`, whose `B53` symbol and bus-specific symbols feed the B53 Makefile.

## Risks
Incorrect `select` usage can force incompatible tag protocol or PHY support into builds. Missing `depends on` can expose drivers when required bus or MMIO APIs are unavailable. Because many sub-Kconfigs are sourced unconditionally inside the `NET_DSA` menu, path or symbol drift in a subdirectory can break menu generation.

## Test/build signals
Useful validation is `make menuconfig`/`olddefconfig` visibility for each symbol and compile tests for representative module and built-in combinations. For the listed B53 files, `B53` and its bus driver symbols must remain reachable only when `NET_DSA` and their bus/MMIO prerequisites are satisfied.
