# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/Makefile

## Purpose
This Makefile defines how the Wangxun GbE PF driver module `ngbe` is built.

## important APIs/data structures
The important build variables are `obj-$(CONFIG_NGBE) += ngbe.o` and `ngbe-objs := ngbe_main.o ngbe_hw.o ngbe_mdio.o ngbe_ethtool.o`. There are no C APIs or runtime data structures in this file.

## control flow
Kbuild includes `ngbe.o` only when `CONFIG_NGBE` is enabled. The module object is linked from the four listed object files in the PF driver directory.

## Dependencies
The module depends on the listed local objects and the shared libwx objects selected elsewhere by the kernel build. Source dependencies include common Wangxun headers and kernel networking/PCI infrastructure.

## integration points
This file is the integration point between Kconfig selection and the PF driver source files. It ensures probe/main logic, hardware reset, MDIO/phylink support, and ethtool operations are linked into one module.

## Risks
If a source file adds externally referenced functions but the Makefile omits its object, the module will fail at link time. The listed build does not include a VF object; VF support is a separate module under `ngbevf`.

## test/build signals
The direct test signal is a successful kernel/module build with `CONFIG_NGBE=y` or `m`, producing `ngbe.o`/`ngbe.ko` from exactly the listed objects.
