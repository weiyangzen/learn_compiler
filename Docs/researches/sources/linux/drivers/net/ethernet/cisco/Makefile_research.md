# Research: sources/linux/drivers/net/ethernet/cisco/Makefile

## Purpose
This Makefile connects the Cisco Ethernet vendor directory to the enic driver build.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_ENIC) += enic/`, which descends into the `enic` subdirectory when the Cisco VIC Ethernet NIC driver is enabled.

## Control flow
Kbuild evaluates `CONFIG_ENIC`; if the symbol is built-in or modular, the enic directory participates in the build with matching linkage semantics.

## Dependencies
The Makefile depends on the `CONFIG_ENIC` symbol defined by `cisco/enic/Kconfig`. It does not define source objects itself.

## Integration points
This file is the build bridge between the top-level Cisco Ethernet directory and `sources/linux/drivers/net/ethernet/cisco/enic/Makefile`.

## Risks
Any additional Cisco drivers would need separate entries here. Removing or renaming the enic directory entry would make `CONFIG_ENIC` selectable but unbuilt.

## Test/build signals
With `CONFIG_ENIC=m`, kbuild should enter `cisco/enic/` and produce `enic.ko`. With `CONFIG_ENIC=y`, enic objects should link into the kernel image.
