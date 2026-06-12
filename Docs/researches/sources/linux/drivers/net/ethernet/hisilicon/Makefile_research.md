# Research: sources/linux/drivers/net/ethernet/hisilicon/Makefile

## Purpose
Maps Hisilicon Ethernet Kconfig symbols to compiled objects and subdirectories.

## Important APIs/Data Structures
Uses kernel `obj-$(CONFIG_...)` build variables for `hix5hd2_gmac.o`, `hip04_eth.o`, `hns_mdio.o`, `hns/`, `hns3/`, `hisi_femac.o`, and `hibmcge/`.

## Control Flow
There is no runtime control flow. Kbuild includes object files conditionally based on the final `.config`. Subdirectory entries delegate additional object composition to nested Makefiles.

## Dependencies
Depends on symbols defined in the adjacent Kconfig and on source files/subdirectories matching the object names.

## Integration Points
This is the build integration layer for all Hisilicon Ethernet drivers in this folder. It connects `CONFIG_HIBMCGE` to the `hibmcge/` module and `CONFIG_HNS`/`CONFIG_HNS3` to their framework subtrees.

## Risks
Object/symbol mismatches cause missing builds or link failures. A driver can be configured in Kconfig but omitted here if the mapping is not kept synchronized.

## Test/Build Signals
Kernel builds with each relevant `CONFIG_*` set should produce the expected object or module. `make M=drivers/net/ethernet/hisilicon` is the local build signal.
