# Research: sources/linux/drivers/net/ethernet/asix/Makefile

## Purpose
This Makefile wires the ASIX AX88796C SPI Ethernet driver into kbuild.

## Important APIs/Data Structures
- `obj-$(CONFIG_SPI_AX88796C) += ax88796c.o` builds the driver when configured.
- `ax88796c-y := ax88796c_main.o ax88796c_ioctl.o ax88796c_spi.o` declares the composite object members.

## Control Flow
kbuild creates `ax88796c.o` from the three listed object files whenever `CONFIG_SPI_AX88796C` is built in or as a module. The module entry/exit functions live in `ax88796c_main.o`, while ethtool/MDIO helpers and SPI helpers are linked in from the other objects.

## Dependencies
The Makefile depends on Kconfig symbol `CONFIG_SPI_AX88796C` and standard Linux kbuild composite-object behavior.

## Integration Points
It is included from the parent Ethernet Makefile through vendor directory traversal. It connects the public option in `Kconfig` with the source files implementing the SPI netdev.

## Risks
Adding or removing source files requires keeping `ax88796c-y` synchronized with exported declarations in the local headers. Missing one member would produce unresolved symbols such as `ax88796c_ethtool_ops` or `axspi_read_reg`.

## Test/Build Signals
The primary signal is successful `M=.../drivers/net/ethernet/asix` or full kernel build for `CONFIG_SPI_AX88796C=m/y`, producing an `ax88796c` module or built-in object.
