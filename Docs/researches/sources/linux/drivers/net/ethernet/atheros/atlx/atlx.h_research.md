# Research: sources/linux/drivers/net/ethernet/atheros/atlx/atlx.h

## Purpose

`atlx.h` is the common hardware-definition header for Attansic/Atheros network drivers in the `atlx` family. It supplies shared error codes, speed/duplex constants, PCI/MMIO register offsets, bit definitions, PHY/MII constants, Wake-on-LAN flags, advertisement masks, timing constants, and a common SPI flash opcode structure.

## Important APIs/data structures

The file does not define callable functions. Its public data structure is `struct atlx_spi_flash_dev`, which records manufacturer name plus write-status, read, program, write-enable, write-disable, read-status, read-ID, sector-erase, and chip-erase opcodes.

Major definition groups cover PCI configuration and VPD/SPI/TWSI registers, PCIe miscellaneous and PHY controls, master control, MDIO control, MAC control, MAC IPG/IFG, station address, multicast hash table, half-duplex, MTU, WOL, descriptor base high register, interrupt status/mask, and MII/PHY capability registers. Constants like `SPEED_10`, `SPEED_100`, `SPEED_1000`, `HALF_DUPLEX`, `FULL_DUPLEX`, `ATLX_ERR_PHY`, and `EEPROM_SUM` provide shared vocabulary for the drivers.

## Control flow

Concrete drivers use these definitions when they reset hardware, program PCIe and MAC registers, perform MDIO transactions, read VPD/SPI flash, set station and multicast addresses, configure Wake-on-LAN, respond to interrupts, and translate PHY status into netdev link state. The header itself has no runtime flow, but it defines the register contract followed by files such as `atl2.c` and shared helpers in `atlx.c`.

## Dependencies

The header includes Linux module and type definitions. It assumes users will include the appropriate I/O accessors and driver-private structs elsewhere. Some MII constants overlap with kernel MII concepts but are namespaced with `MII_ATLX_*` where they are vendor-specific.

## Integration points

`atl2.h` includes this header and layers L2-specific registers, descriptor formats, and adapter state on top. `atlx.c` includes it for shared MAC, interrupt, VLAN, and PHY helper code. The constants are intended to keep related Attansic drivers aligned on register names and bit meanings.

## Risks

This is a broad hardware contract header, so incorrect bit definitions affect multiple driver paths. Some definitions are incomplete or carry FIXME markers, such as `TWSI_CTRL_SMB_SLV_ADDR`. There are duplicate-ish generic names, including `MII_DBG_ADDR`, `PCI_REG_COMMAND`, and advertisement constants, that can collide conceptually with other headers even if C preprocessing permits them. Hardware register layout assumptions must match all chip variants that include this header.

## Test/build signals

The primary build signal is clean compilation of all `atlx` users. Runtime validation comes from successful MDIO reads/writes, MAC and multicast programming, WOL behavior, PCIe reset handling, and ethtool register dumps that match expected device values. Any change here should be tested against every driver that includes it, not just `atl2.c`.
