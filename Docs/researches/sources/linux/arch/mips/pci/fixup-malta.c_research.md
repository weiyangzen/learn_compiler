# Research: sources/linux/arch/mips/pci/fixup-malta.c

## Purpose
Supplies IRQ routing and PIIX4-specific PCI fixups for the Malta platform. It interrogates the PIIX4 southbridge for PIRQ routing and enables several chipset features that firmware may not have configured.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. `pci_irq` stores the runtime mapping from logical PCI pins `PCIA`..`PCID` to CPU IRQs, while `irq_tab` describes slot/pin swizzling. Fixup handlers include `malta_piix_func3_base_fixup`, `malta_piix_func0_fixup`, `malta_piix_func1_fixup`, and `quirk_dlcsetup`, all registered with the PCI fixup framework.

## Control Flow
An early fixup programs a sane PM I/O base and enables access. Header fixups then read the PIIX4 PIRQ routing registers into `pci_irq`, optionally adjust top-of-memory and IDE decode, enable SERIRQ behavior, and allow special cycles. A final fixup enables delayed transaction and passive-release compatibility bits. Once this state exists, `pcibios_map_irq` swizzles by slot/pin through `irq_tab` and then resolves the result through `pci_irq`.

## Dependencies
Depends on PIIX4 register definitions from `<asm/mips-boards/piix4.h>` and generic PCI config helpers.

## Integration Points
This is Malta’s board-level complement to the host-bridge code. It uses the standard PCI fixup callback mechanism and provides the IRQ mapping hook consumed after enumeration.

## Risks
The path depends on chipset-specific register semantics and the assumption that the runtime slot topology matches `irq_tab`. If firmware or emulation changes PIRQ programming unexpectedly, devices can receive wrong interrupts.

## Test/Build Signals
Build coverage is straightforward. Runtime signals include correct PIIX4-derived IRQ mappings, functional SERIRQ/special-cycle behavior, and working onboard and slotted PCI devices on Malta systems or Malta-style emulators.
