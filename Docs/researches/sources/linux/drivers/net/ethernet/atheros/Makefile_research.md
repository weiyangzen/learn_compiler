# Research: sources/linux/drivers/net/ethernet/atheros/Makefile

## Purpose
This Makefile maps Atheros Ethernet Kconfig symbols to their driver objects or subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_AG71XX) += ag71xx.o` builds the platform MAC driver.
- `obj-$(CONFIG_ALX) += alx/` descends into the ALX PCIe driver directory.
- ATL symbols descend into legacy driver directories.

## Control Flow
kbuild includes this Makefile from the broader Ethernet driver build. Enabled symbols add either a single object or a subdirectory to the build graph.

## Dependencies
The file depends on Kconfig symbols from the same directory and standard kbuild traversal semantics.

## Integration Points
It connects `AG71XX` to `ag71xx.c` and `ALX` to `alx/Makefile`, where `main.o`, `ethtool.o`, and `hw.o` are linked.

## Risks
Driver directory and object names must remain synchronized with Kconfig. A missing subdirectory traversal would cause enabled configs to silently omit driver objects.

## Test/Build Signals
Full or directory builds with `CONFIG_AG71XX=m/y` and `CONFIG_ALX=m/y` should produce the expected objects/modules and no unresolved symbols.
