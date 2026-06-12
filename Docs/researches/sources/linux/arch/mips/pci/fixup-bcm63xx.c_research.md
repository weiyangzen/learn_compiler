# Research: sources/linux/arch/mips/pci/fixup-bcm63xx.c

## Purpose
Supplies BCM63xx board-level PCI BIOS hooks, mainly a fixed IRQ mapping policy for legacy PCI devices.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. The key dependency is `bcm63xx_get_irq_number(IRQ_PCI)`, which converts the platform PCI interrupt source into a Linux IRQ number.

## Control Flow
`pcibios_map_irq` ignores slot and pin fanout and always returns the single BCM63xx PCI IRQ. `pcibios_plat_dev_init` performs no extra device setup and returns success.

## Dependencies
Depends on `<bcm63xx_cpu.h>` for IRQ translation and on the generic PCI core for calling these hooks during enumeration and enablement.

## Integration Points
Complements the BCM63xx host-controller and config-ops code elsewhere in the subtree. Once enumeration finds devices, this file gives them a platform IRQ and satisfies the required arch PCI BIOS hooks.

## Risks
The implementation assumes one shared PCI interrupt line. Boards or bridges with more complex routing would need different logic, so this file is only safe for the BCM63xx wiring model.

## Test/Build Signals
Build signal is successful compilation with BCM63xx support enabled. Runtime signal is BCM63xx PCI devices receiving the expected shared interrupt and enabling cleanly without additional fixups.
