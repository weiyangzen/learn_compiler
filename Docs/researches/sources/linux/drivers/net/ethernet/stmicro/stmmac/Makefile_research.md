# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/Makefile

## Purpose
This Makefile assembles the STMMAC core object and maps platform, PCI, and SoC glue Kconfig symbols to their implementation objects.

## Important APIs/Data Structures
The composite `stmmac.o` includes core files such as `stmmac_main.o`, ethtool, MDIO, ring/chain modes, descriptor variants, DMA engines, MAC cores, PTP, MMC, safety, TC, selftest support, and XGMAC/XLGMAC variants. Separate objects are emitted for `stmmac-platform.o`, `stmmac-pci.o`, and individual DWMAC glue drivers.

## Control Flow
Kbuild first builds the composite `stmmac.o` for `CONFIG_STMMAC_ETH`. Optional objects are appended to that composite according to feature symbols. Glue drivers are built as separate objects controlled by their Kconfig symbols and call into the common core/platform/PCI helpers.

## Dependencies
The object list depends on Kconfig symbols from the adjacent Kconfig file and on local source names staying synchronized. The `stmmac-platform-objs` and `stmmac-pci-objs` aliases map wrapper module names to source files.

## Integration Points
This file is the build integration point for the listed STMMAC sources: `chain_mode.c` enters the core composite, platform glue files map to their `DWMAC_*` symbols, and `dwmac-intel.c` maps to PCI `DWMAC_INTEL`.

## Risks
The core composite is large and shared; removing or renaming a file breaks every stmmac build. Glue symbols must stay aligned with Kconfig names. Some drivers are built as separate modules even though they depend on shared exported stmmac helpers, so module ordering and symbol exports matter.

## Test/Build Signals
Build with `CONFIG_STMMAC_ETH=m` should produce `stmmac.ko`. Enabling individual glue options should produce their corresponding modules/objects, including `dwmac-anarion.o`, `dwmac-dwc-qos-eth.o`, `dwmac-eic7700.o`, `dwmac-generic.o`, `dwmac-imx.o`, `dwmac-ingenic.o`, `dwmac-intel-plat.o`, and `dwmac-intel.o`.
