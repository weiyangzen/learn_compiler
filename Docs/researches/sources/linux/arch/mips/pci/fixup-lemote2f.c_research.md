# Research: sources/linux/arch/mips/pci/fixup-lemote2f.c

## Purpose
Handles PCI IRQ routing and CS5536/NEC device-specific fixups for Lemote Loongson 2F systems. It bridges generic PCI enumeration with the board’s fixed slot wiring and southbridge configuration requirements.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. The `irq_tab` table defines slot/pin routing for onboard devices and the external PCI slot. Fixup handlers such as `loongson_cs5536_isa_fixup`, `loongson_cs5536_ide_fixup`, `loongson_cs5536_acc_fixup`, `loongson_cs5536_ohci_fixup`, `loongson_cs5536_ehci_fixup`, and `loongson_nec_fixup` are registered through `DECLARE_PCI_FIXUP_HEADER`.

## Control Flow
`pcibios_map_irq` first distinguishes normal PCI slots from the CS5536 southbridge device. Standard slots use the static routing table and return `LOONGSON_IRQ_BASE + virq`. The CS5536 path switches on function number, writes `PCI_INTERRUPT_LINE`, and returns fixed southbridge-specific IRQs for IDE, audio, and USB. The header fixups then program CS5536 interrupt enables, IDE mode, audio latency, OHCI/EHCI behavior, and limit the NEC USB controller to two ports.

## Dependencies
Depends on Loongson platform headers, CS5536 PCI/MSR register definitions, and the `_rdmsr`/`_wrmsr` helpers exported by `ops-loongson2.c`.

## Integration Points
Integrates tightly with the Loongson PCI config backend and the CS5536 southbridge implementation. The MSR-based EHCI fixup shows cross-file coupling to the low-level config access layer.

## Risks
The file relies on board-specific slot numbering and exact CS5536 function layout. Misordered or missing fixups would leave interrupts or peripheral configuration incorrect. The EHCI fixup uses MSR access side effects, so backend changes in `ops-loongson2.c` can affect this file.

## Test/Build Signals
Runtime signals include correct IRQ assignment logs, working CS5536 IDE/audio/USB functions, and successful operation of the external NEC USB controller and add-in PCI devices on Lemote 2F hardware.
