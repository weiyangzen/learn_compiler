# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/Makefile

## Purpose
Build manifest for MT76x2 common, PCIe, and USB objects.

## Important APIs/Data Structures
Defines object targets `mt76x2-common.o`, `mt76x2e.o`, and `mt76x2u.o`, with common sources `eeprom.o mac.o init.o phy.o mcu.o`, PCIe sources `pci.o pci_main.o pci_init.o pci_mcu.o pci_phy.o`, and USB sources outside this work item.

## Control Flow
The kernel build system includes object lists based on Kconfig symbols. Common code is linked into both PCIe and USB variants, while bus-specific object lists provide probe, main ops, MCU, and PHY implementations.

## Dependencies
Depends on Kbuild semantics and symbols from `Kconfig`; source names must match actual files in the mt76x2 directory.

## Integration Points
Integrates this subset with the Linux kernel module build. The listed PCI files in this research group are selected through `mt76x2e-y`, while shared files are selected through `mt76x2-common-y`.

## Risks
Missing or stale object entries cause unresolved symbols or dead code. Adding common-only symbols in bus-specific files can create link asymmetry between PCIe and USB builds.

## Test/Build Signals
Build signals are successful `CONFIG_MT76x2_COMMON`, `CONFIG_MT76x2E`, and `CONFIG_MT76x2U` module links. Kbuild catches nonexistent objects and most unresolved exported/local symbols.
