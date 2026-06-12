# Research: sources/linux/drivers/net/ethernet/nvidia/Makefile

## Purpose
This Makefile connects the NVIDIA Ethernet Kconfig symbol to the `forcedeth` driver object.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_FORCEDETH) += forcedeth.o`. Kbuild expands it to include `forcedeth.o` when `CONFIG_FORCEDETH=y` or to build a loadable module when `CONFIG_FORCEDETH=m`.

## Control flow
There is no runtime control flow. During the kernel build, Kbuild reads this directory Makefile and conditionally schedules compilation of `forcedeth.c` based on `CONFIG_FORCEDETH`.

## Dependencies
The rule depends on `forcedeth.c` existing in the same directory and on the `CONFIG_FORCEDETH` symbol supplied by the NVIDIA Ethernet Kconfig fragment.

## Integration points
This is the build-system integration point between the Kconfig option and the PCI driver registered by `module_pci_driver(forcedeth_pci_driver)` in `forcedeth.c`.

## Risks
The Makefile is intentionally narrow. Any additional NVIDIA Ethernet source file would need an explicit rule here, and a mismatch between Kconfig symbol name and object rule would silently remove the driver from configured builds.

## Test/build signals
Expected signals are `forcedeth.o` linked into vmlinux for `CONFIG_FORCEDETH=y`, `forcedeth.ko` produced for `CONFIG_FORCEDETH=m`, and no forcedeth object when `CONFIG_FORCEDETH` is unset.
