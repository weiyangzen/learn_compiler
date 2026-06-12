# Research: sources/linux/drivers/net/ethernet/sun/Makefile

## Purpose

This Makefile maps Sun Ethernet Kconfig symbols to driver objects. It is the build-system counterpart to `drivers/net/ethernet/sun/Kconfig`.

## Important APIs/data structures

The important build variables are `obj-$(CONFIG_HAPPYMEAL)`, `obj-$(CONFIG_SUNQE)`, `obj-$(CONFIG_SUNBMAC)`, `obj-$(CONFIG_SUNGEM)`, `obj-$(CONFIG_CASSINI)`, `obj-$(CONFIG_SUNVNET_COMMON)`, `obj-$(CONFIG_SUNVNET)`, `obj-$(CONFIG_LDMVSW)`, and `obj-$(CONFIG_NIU)`.

Each assignment names the object built for the corresponding driver: `sunhme.o`, `sunqe.o`, `sunbmac.o`, `sungem.o`, `cassini.o`, `sunvnet_common.o`, `sunvnet.o`, `ldmvsw.o`, and `niu.o`.

## Control flow

Kbuild expands each `obj-$(CONFIG_*)` line according to the configuration value. Built-in `y` symbols add the object to built-in linkage; module `m` symbols build loadable modules; unset symbols contribute nothing.

## Dependencies

This file depends on Kbuild and on Kconfig symbols defined for the Sun Ethernet menu. It assumes the named source/object targets exist in the same directory.

## Integration points

The Makefile integrates the Sun driver directory into the kernel build. It does not encode dependency logic itself; dependencies are controlled by Kconfig, while this file performs the object selection.

## Risks

Any mismatch between Kconfig symbols and object names would prevent a configured driver from building. Because this file is simple, most risk is coordination risk with Kconfig or renamed source files.

## Test/build signals

Build validation is direct: enabling each `CONFIG_*` symbol should compile the matching object as built-in or module. An allmodconfig or targeted per-symbol build would cover every assignment in this file.
