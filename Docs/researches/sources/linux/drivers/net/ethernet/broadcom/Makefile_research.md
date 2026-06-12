# Research: sources/linux/drivers/net/ethernet/broadcom/Makefile

## Purpose

This Makefile maps Broadcom Ethernet Kconfig symbols to the objects and subdirectories built by Kbuild. For this work item, it is the parent build integration point for the ASP 2.0 driver.

## Important APIs/data structures

The file is declarative Kbuild syntax. It uses `obj-$(CONFIG_...) += ...` entries for individual objects and driver subdirectories, including `b44.o`, `bcm4908_enet.o`, `bcm63xx_enet.o`, `genet/`, `bnx2.o`, `cnic.o`, `bnx2x/`, `sb1250-mac.o`, `tg3.o`, `bgmac.o`, `bcmsysport.o`, `bnxt/`, `asp2/`, `bnge/`, and the ASP module object `bcm-asp.o`.

## Control flow

When Kbuild evaluates the directory, enabled configuration symbols append objects or subdirectories to the build. `CONFIG_BCMASP` has two effects: it descends into `asp2/`, and it builds `bcm-asp.o`. The composite object definition `bcm-asp-objs := bcmasp.o bcmasp_intf.o bcmasp_ethtool.o` tells Kbuild to link the three ASP implementation units into one module or built-in object.

## Dependencies

This Makefile depends on the symbols declared in `Kconfig` and on the corresponding source files existing in this directory or child directories. The ASP entry depends on `sources/linux/drivers/net/ethernet/broadcom/asp2/Makefile`, `bcmasp.c`, `bcmasp_intf.c`, and `bcmasp_ethtool.c`.

## Integration points

The parent kernel networking build includes this Makefile after the Broadcom vendor symbol is considered. The ASP-specific `asp2/Makefile` provides the local object mapping inside the subdirectory, while this parent file defines the composite `bcm-asp` linkage and the symbol gate. This is what turns the platform driver in `bcmasp.c` into a loadable module named from the composite object.

## Risks

The ASP driver is represented both as a subdirectory entry and as a composite object definition. This is consistent only because the subdirectory Makefile also declares `obj-$(CONFIG_BCMASP) += bcm-asp.o`; divergence between the two files would break or duplicate builds. If new ASP source files are added, they must be added to the composite object list, not only to the subdirectory.

## Test/build signals

Build with `CONFIG_BCMASP=m` should produce a `bcm-asp` module composed of `bcmasp.o`, `bcmasp_intf.o`, and `bcmasp_ethtool.o`. Build with `CONFIG_BCMASP=y` should link the same composite object built-in. Kbuild warnings about missing `bcm-asp-objs`, duplicate objects, or unresolved ASP symbols would point to integration problems here.
