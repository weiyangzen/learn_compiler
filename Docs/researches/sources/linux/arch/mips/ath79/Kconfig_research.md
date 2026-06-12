# Research: sources/linux/arch/mips/ath79/Kconfig

## Purpose
This Kconfig file enumerates the supported ath79 SoC families and the optional `PCI_AR724X` support symbol used by multiple chip generations.

## Important APIs/Data Structures
- Boolean SoC symbols: `SOC_AR71XX`, `SOC_AR724X`, `SOC_AR913X`, `SOC_AR933X`, `SOC_AR934X`, and `SOC_QCA955X`.
- `PCI_AR724X` is a shared hidden-enablement symbol selected by the SoCs that can host that PCI block.
- Several symbols `select HAVE_PCI` when the hardware family supports PCI.

## Control Flow
No runtime flow. During configuration, enabling `ATH79` exposes these subfamily symbols and their implied PCI support relationships.

## Dependencies
- Parent `ATH79` symbol.
- Optional `PCI` symbol for `select PCI_AR724X if PCI`.

## Integration Points
These symbols drive compilation and feature availability across ath79 platform code and PCI support code elsewhere in the tree.

## Risks
- The symbols default to `n`, so machine support depends on board or defconfig code selecting the right family.
- PCI support is indirect for some families, which can be easy to overlook during config review.

## Test/Build Signals
- Main signals are correct menu visibility and object selection for ath79 builds.
