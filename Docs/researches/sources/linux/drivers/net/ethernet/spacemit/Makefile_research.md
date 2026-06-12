# Research: sources/linux/drivers/net/ethernet/spacemit/Makefile

## Purpose
This Makefile connects the SpacemiT K1 EMAC Kconfig symbol to the object built by kbuild.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_SPACEMIT_K1_EMAC) += k1_emac.o`.

## Control Flow
When `CONFIG_SPACEMIT_K1_EMAC=y`, `k1_emac.o` is linked into the kernel. When it is `m`, the same object is built as the `k1_emac` module. When unset, no SpacemiT Ethernet object is built from this directory.

## Dependencies
This file depends on Kconfig providing `CONFIG_SPACEMIT_K1_EMAC` and on the local source file `k1_emac.c` plus its local header `k1_emac.h`.

## Integration Points
The parent Ethernet Makefile must descend into the `spacemit/` directory for this rule to matter. The module name described in Kconfig matches the object basename.

## Risks
There are no composite objects or conditional helper objects here, so any future file split must update this Makefile. If the Kconfig symbol changes name, the driver silently stops building.

## Test/Build Signals
Build checks are straightforward: `CONFIG_SPACEMIT_K1_EMAC=m` should produce `k1_emac.ko`, and `CONFIG_SPACEMIT_K1_EMAC=y` should link the driver into vmlinux.
