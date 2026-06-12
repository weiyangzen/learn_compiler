# Research: sources/linux/drivers/net/ethernet/stmicro/Makefile

## Purpose
This Makefile descends into the STMMAC driver directory when the STMMAC Ethernet core is selected.

## Important APIs/Data Structures
The only active rule is `obj-$(CONFIG_STMMAC_ETH) += stmmac/`.

## Control Flow
If `CONFIG_STMMAC_ETH` is enabled built-in or as a module, kbuild processes the `stmmac/` subdirectory. If the symbol is unset, no objects under this directory are considered.

## Dependencies
The rule depends on `CONFIG_STMMAC_ETH` from the child Kconfig and on the `stmmac/Makefile` providing all concrete object mappings.

## Integration Points
This file bridges the vendor-level directory into the STMMAC core, platform, PCI, and glue drivers.

## Risks
All STMicro Ethernet content currently flows through `CONFIG_STMMAC_ETH`; adding a non-STMMAC driver would require a new rule or it would not build. If child glue symbols are enabled without `STMMAC_ETH`, this parent rule prevents them from compiling.

## Test/Build Signals
Build tests should confirm that enabling `CONFIG_STMMAC_ETH=m` descends into `stmmac/` and that disabling it leaves the subtree out of the build.
