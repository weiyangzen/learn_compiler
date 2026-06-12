# Research: sources/linux/drivers/parisc/iosapic.c

## Purpose
`iosapic.c` manages PA-RISC I/O SAPIC interrupt routing for PCI devices. It loads firmware interrupt routing tables, registers integrated I/O SAPICs, maps PCI interrupt pins to SAPIC input lines, allocates CPU transaction IRQs, and programs interrupt redirection table entries.

## Important APIs/Data Structures
- `iosapic_register()` creates an `iosapic_info` for an SAPIC HPA/MMIO address and allocates its `vector_info` array.
- `iosapic_fixup_irq()` is called by PCI host bridge code to assign a Linux IRQ to a `pci_dev`.
- `iosapic_serial_irq()` provides a 64-bit serial-device IRQ lookup path.
- `iosapic_interrupt_type` is the IRQ chip that masks, unmasks, acknowledges, EOIs, and optionally retargets SAPIC interrupts.
- Global `irt_cell` and `irt_num_entry` hold firmware IRT entries loaded at boot.

## Control Flow
`iosapic_init()` runs early, gets the PAT cell number when needed, and loads the IRT through PAT or legacy PDC calls. LBA probe later calls `iosapic_register()`, which ignores SAPICs absent from the IRT, reads the SAPIC version, sizes the IRdT, initializes vectors, and links the SAPIC into `iosapic_list`. During PCI fixup, `iosapic_fixup_irq()` handles SuperIO special cases, translates PCI interrupt pins through `iosapic_xlate_pin()`, finds the matching IRT entry, initializes the vector once, allocates a transaction IRQ, precomputes EOI data/address, claims the CPU IRQ with the SAPIC irqchip, and stores the IRQ in `pcidev->irq`. Unmasking computes IRdT low/high data and writes the SAPIC registers, then sends an EOI to surface already-asserted level interrupts.

## Dependencies
The driver depends on PDC/PAT firmware calls, PCI config access, PA-RISC transaction IRQ helpers, CPU IRQ ack/EOI helpers, `iosapic_private.h` structures, `asm/ropes.h`, and optionally `superio_fixup_irq()` when SuperIO support is enabled.

## Integration Points
`lba_pci.c` calls `iosapic_register()` during host bridge probe and `iosapic_fixup_irq()` while fixing each scanned PCI bus. `superio.c` integrates through the SuperIO special path. Serial drivers on 64-bit systems can use exported `iosapic_serial_irq()`. The IRQ core invokes this file's mask/unmask/eoi callbacks for assigned PCI IRQs.

## Risks
Several error paths use `BUG_ON()` or `panic()` for firmware or IRQ allocation failures. Legacy systems without IRT cannot support the full PAT routing flow. The code assumes HP-specific bridge pin swizzling and only one level of routing skew. Interrupt vectors are allocated for every present PCI device during fixup, before drivers request them.

## Test/Build Signals
Runtime signals include successful IRT loading, LBA SAPIC registration, PCI devices receiving valid IRQs, correct level-trigger EOI behavior, SuperIO IRQ remapping, and SMP affinity changes updating IRdT destination fields. Build coverage should include 32-bit, 64-bit, `CONFIG_SUPERIO`, and SMP variants.
