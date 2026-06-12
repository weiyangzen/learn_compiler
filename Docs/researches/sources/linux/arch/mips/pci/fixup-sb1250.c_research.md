# Research: sources/linux/arch/mips/pci/fixup-sb1250.c

## Purpose
Implements several PCI/HT bridge quirks for SiByte SB1250-family systems, especially around timeout programming, class-code correction, and 32-bit DMA limits.

## Important APIs/Data Structures
Important callbacks are `quirk_sb1250_pci`, `quirk_sb1250_pci_dac`, `quirk_sb1250_ht`, and `quirk_sp1011`, each registered with a `DECLARE_PCI_FIXUP_*` macro. `struct sb1250_bus_dma_limit_exclude` tracks the bus range behind the HT bridge that should retain DAC capability.

## Control Flow
Early fixups program finite TRDY timeouts on the SB1250 PCI host bridge and SP1011 HT/PCI bridge, and rewrite the SB1250 HT bridge class code to look like a normal PCI bridge. A final fixup walks the PCI bus with `pci_walk_bus`: devices on the primary 32-bit PCI fabric get `bus_dma_limit = DMA_BIT_MASK(32)`, except for devices behind the detected HT bridge subordinate range.

## Dependencies
Depends on generic PCI fixup infrastructure, DMA-mapping types, and SiByte vendor/device IDs.

## Integration Points
Interacts with the generic DMA layer through `dev->dev.bus_dma_limit`, with PCI bridge discovery through `pci_walk_bus`, and with early/final fixup ordering in the PCI core.

## Risks
The DAC exclusion logic depends on discovering the HT bridge before its downstream devices in the bus walk. The file also encodes hardware limits that are easy to forget when changing bridge topology or DMA assumptions elsewhere.

## Test/Build Signals
Runtime validation includes correct class identification of the HT bridge, programmed timeout registers, and expected 32-bit DMA restriction on direct PCI devices while HT-downstream devices keep wider addressing.
