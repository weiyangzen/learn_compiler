# Research: sources/linux/drivers/net/wireless/quantenna/Makefile

## Purpose
This Makefile connects the Quantenna vendor directory to the qtnfmac subdirectory in Kbuild.

## Important APIs/Data Structures
The rule `obj-$(CONFIG_QTNFMAC) += qtnfmac/` descends into the common qtnfmac directory when the core qtnfmac symbol is enabled.

## Control Flow
Kbuild includes the qtnfmac subdirectory for built-in or modular builds of `CONFIG_QTNFMAC`. No objects are compiled directly from the vendor directory.

## Dependencies
It depends on the nested `CONFIG_QTNFMAC` symbol, which is selected by `CONFIG_QTNFMAC_PCIE` in the assigned Kconfig.

## Integration Points
The file bridges top-level wireless vendor build logic to qtnfmac core and PCIe module builds defined in `quantenna/qtnfmac/Makefile`.

## Risks
If `CONFIG_QTNFMAC_PCIE` selects `QTNFMAC` but this Makefile rule changes, the user-visible PCIe module could stop linking its shared core. Additional future Quantenna drivers would require careful accumulation rather than replacing this rule.

## Test/Build Signals
With `CONFIG_QTNFMAC=y/m`, Kbuild should enter `drivers/net/wireless/quantenna/qtnfmac/`. With the symbol disabled, this vendor directory contributes no objects.
