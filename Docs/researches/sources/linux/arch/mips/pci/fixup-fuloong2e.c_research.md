# Research: sources/linux/arch/mips/pci/fixup-fuloong2e.c

## Purpose
Provides IRQ routing and southbridge/USB controller fixups for the Lemote Fuloong 2E platform. It programs VIA 686B multifunction southbridge details and NEC USB controller settings that firmware either leaves incomplete or programs differently from Linux expectations.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. The stateful piece is `sb_slot`, learned from the ISA bridge fixup and later reused for IRQ routing. Header fixups include `loongson2e_686b_func0_fixup` through `func5_fixup` and `loongson2e_nec_fixup`, all registered via `DECLARE_PCI_FIXUP_HEADER`.

## Control Flow
During PCI header fixup, the ISA bridge handler records the southbridge slot and programs interrupt, PnP, decode, and routing registers. Other function-specific fixups configure IDE, per-function interrupt lines, and AC97 behavior. After enumeration, `pcibios_map_irq` checks whether a device is on the southbridge slot and uses function-based fixed IRQs there; otherwise it maps add-in devices onto `LOONGSON_IRQ_BASE + 25 + pin`.

## Dependencies
Depends on generic PCI config helpers, Loongson platform IRQ numbering, and direct x86-style port I/O for the VIA interrupt mode setup.

## Integration Points
Integrates the generic Loongson/PCI enumeration path with VIA 686B southbridge behavior. The IRQ routing hook and fixup registrations are the main handoff points to the rest of the kernel PCI stack.

## Risks
This file hard-codes register values and IRQ conventions for one board family. The `sb_slot` side effect is important: if the ISA bridge fixup does not run first, later IRQ mapping could be wrong. Direct chipset programming also makes this sensitive to undocumented firmware differences.

## Test/Build Signals
Good runtime signals are boot logs from the VIA fixups, functioning IDE/audio/USB devices on the programmed IRQs, and working interrupts for both the southbridge functions and external PCI devices on Fuloong 2E hardware.
