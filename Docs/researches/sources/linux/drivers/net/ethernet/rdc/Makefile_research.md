# Research: sources/linux/drivers/net/ethernet/rdc/Makefile

## Purpose

This Makefile wires the RDC Ethernet driver objects into the kernel build according to Kconfig selections.

## Important APIs/Data Structures

- `obj-$(CONFIG_R6040) += r6040.o` builds the RDC R6040 driver when the `R6040` Kconfig symbol is enabled.

## Control Flow

- There is no runtime control flow.
- During kbuild evaluation, `CONFIG_R6040=y` links `r6040.o` built-in and `CONFIG_R6040=m` builds it as a module.

## Dependencies

- Depends on kbuild's `obj-*` mechanism.
- Depends on the `CONFIG_R6040` symbol defined in the sibling Kconfig file.

## Integration Points

- Connects `sources/linux/drivers/net/ethernet/rdc/r6040.c` to the build.
- The generated object contains the module PCI driver declared by `module_pci_driver(r6040_driver)`.

## Risks

- A mismatch between Kconfig symbol and Makefile object name would silently prevent the driver from building.
- Additional RDC drivers would need separate object lines; this file currently only covers R6040.

## Test/Build Signals

- Build signal: `CONFIG_R6040=m` should emit `r6040.ko`; `CONFIG_R6040=y` should include the object in the built-in tree.
- Negative signal: with `CONFIG_R6040=n`, no RDC driver object should be built from this directory.
