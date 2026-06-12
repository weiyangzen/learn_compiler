# Research: sources/linux/arch/mips/pci/fixup-rbtx4927.c

## Purpose
Implements board-specific PCI interrupt rotation for the Toshiba RBTX4927 platform.

## Important APIs/Data Structures
Exports `rbtx4927_pci_map_irq`. It uses `txx9_pci_option`, `TXX9_PCI_OPT_PICMG`, the `TX4927_PCIC_IDSEL_AD_TO_SLOT` helper, and board IRQ constants such as `RBTX4927_IRQ_IOC_PCIA` through `PCID`.

## Control Flow
The function starts from the PCI interrupt pin, converts it to a zero-based index, applies a different swizzle for the CardSlot versus the backplane, then maps the resulting logical line back to one of the four IOC PCI interrupts. PICMG mode changes the backplane rotation formula.

## Dependencies
Depends on TXX9/TX4927 platform PCI headers and board IRQ definitions.

## Integration Points
This function is consumed by the broader TX4927 PCI support path for assigning Linux IRQs after device enumeration.

## Risks
The logic is entirely board-topology-specific. A wrong slot constant or option bit would misroute every interrupt because there is no validation or fallback path.

## Test/Build Signals
Useful runtime signals are working interrupt delivery for both CardBus/CardSlot devices and backplane devices under normal and PICMG configurations.
