# Research: sources/linux/drivers/net/ethernet/sfc/falcon/Makefile

## Purpose

This Makefile defines the object composition for the Falcon/SFC4000 driver module. It tells Kbuild which source files form `sfc-falcon.o` and which configuration options control building the module and optional MTD support.

## Important APIs/data structures

- `sfc-falcon-y` lists the core object files linked into the driver: `efx.o`, `nic.o`, `farch.o`, `falcon.o`, `tx.o`, `rx.o`, `selftest.o`, `ethtool.o`, PHY implementations, MDIO support, and board support.
- `sfc-falcon-$(CONFIG_SFC_FALCON_MTD) += mtd.o` conditionally adds MTD support.
- `obj-$(CONFIG_SFC_FALCON) += sfc-falcon.o` connects the Kconfig option to the final built-in or modular target.

## Control flow

The build flow is Kbuild-driven. When `CONFIG_SFC_FALCON` is enabled, Kbuild links the listed `sfc-falcon-y` objects into `sfc-falcon.o`. If `CONFIG_SFC_FALCON_MTD` is enabled, `mtd.o` is included in that link.

## Dependencies

The Makefile depends on Kconfig symbols from the sibling `Kconfig`. The listed objects depend on each other through shared Falcon headers and driver-wide interfaces; for example, `efx.o` supplies PCI/netdev lifecycle, `ethtool.o` supplies ethtool ops, `tx.o` and `rx.o` supply datapath operations, and PHY/board files supply port-specific behavior.

## Integration points

The final target name integrates with the Kconfig help text and module metadata in `efx.c`. It also defines the link boundary for all Falcon driver symbols, making the object list the authoritative inventory of compiled Falcon driver components.

## Risks

- Missing an object from `sfc-falcon-y` can lead to unresolved symbols or incomplete device support.
- Adding optional code without a matching `CONFIG_*` guard can break configurations that lack the required subsystem.
- The object order can matter for module initialization data references and link-time diagnostics, so changes should be made conservatively.

## Test/build signals

The key signal is successful Kbuild compilation for `CONFIG_SFC_FALCON=y` and `CONFIG_SFC_FALCON=m`. MTD coverage should verify that `mtd.o` is linked only when `CONFIG_SFC_FALCON_MTD=y`. A module build should produce `sfc-falcon.ko` with symbols resolved from the listed object files.
