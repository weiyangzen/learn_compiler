# Research: sources/linux/drivers/net/ethernet/marvell/prestera/Makefile

## Purpose
`Makefile` maps Prestera Kconfig symbols to kernel objects and defines the object list that composes the core `prestera` module.

## Important APIs/Data Structures
The build rules are `obj-$(CONFIG_PRESTERA) += prestera.o`, `prestera-objs := ...`, and `obj-$(CONFIG_PRESTERA_PCI) += prestera_pci.o`. The core object list includes main, hardware, DSA, RX/TX, devlink, ethtool, switchdev, ACL, flow, flower, span, counter, router, router hardware, and matchall objects.

## Control Flow
There is no runtime flow. Kbuild combines the listed objects into `prestera.o` when `CONFIG_PRESTERA` is enabled and builds `prestera_pci.o` when `CONFIG_PRESTERA_PCI` is enabled.

## Dependencies
The Makefile depends on Kbuild and the symbols declared in `Kconfig`. The object list assumes the named `.c` files exist in the same directory.

## Integration Points
The listed files include `prestera_acl.o` and `prestera_counter.o`, which are part of this research set. The PCI transport is built separately from the core module.

## Risks
Missing an object from `prestera-objs` can cause unresolved symbols or disabled functionality. Adding an object without matching Kconfig dependencies can create build failures for configurations that omit required subsystems.

## Test/Build Signals
Build signals include successful `CONFIG_PRESTERA=m` producing `prestera.ko`, successful `CONFIG_PRESTERA_PCI=m` producing `prestera_pci.ko`, and no unresolved Prestera symbols at modpost.
