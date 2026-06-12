# Research: sources/linux/drivers/net/ethernet/microchip/lan865x/Kconfig

## Purpose
This Kconfig fragment adds build-time configuration for the Microchip LAN865x 10BASE-T1S MAC-PHY Ethernet driver.

## Important APIs/Data Structures
It defines `CONFIG_LAN865X` as a tristate option named "LAN865x support". The option depends on `SPI` and selects `OA_TC6`, which supplies the OPEN Alliance TC6 SPI MAC-PHY support used by the driver.

## Control Flow
When `NET_VENDOR_MICROCHIP` is enabled, this menu exposes the LAN865x option. If selected as built-in or module, the Makefile can include `lan865x.o`. The help text states the supported devices are LAN8650/1 Rev.B0/B1 and that module builds produce `lan865x`.

## Dependencies
The only explicit dependency is the SPI subsystem. The selected `OA_TC6` dependency is essential because `lan865x.c` delegates transport setup, register access, TX, teardown, and zero-align receive configuration to OA-TC6 helpers.

## Integration Points
This file integrates the driver into the Microchip Ethernet vendor menu and feeds the local Makefile through `CONFIG_LAN865X`.

## Risks
The option does not independently select PHYLIB or networking core symbols, so it assumes surrounding Ethernet driver menus provide the broader networking context. Device support is documented for specific silicon revisions, and enabling it for other revisions may require extra validation.

## Test/Build Signals
Expected build signals are `CONFIG_LAN865X=m` producing `lan865x.ko` and `CONFIG_LAN865X=y` linking it built-in. Configuration should also enable OA-TC6 support automatically.
