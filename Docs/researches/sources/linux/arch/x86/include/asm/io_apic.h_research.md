# Research: sources/linux/arch/x86/include/asm/io_apic.h

## Purpose
Declares the x86 IO-APIC register layout, route-entry representation, GSI/IRQ mapping helpers, and runtime hooks for setup, save/restore, masking, and IRQ-domain integration.

## Important APIs/Data Structures
- Exported or inline routines: `mpc_ioapic_id`, `mpc_ioapic_addr`, `ioapic_insert_resources`, `arch_early_ioapic_init`, `save_ioapic_entries`, `mask_ioapic_entries`, `restore_ioapic_entries`, `setup_ioapic_ids_from_mpc`, `mp_find_ioapic`, `mp_find_ioapic_pin`, `mp_unmap_irq`, `mp_unregister_ioapic` (plus 12 more in the file)
- Key data structures: structs `<anonymous>`, `IO_APIC_route_entry`, `irq_alloc_info`, `ioapic_domain_cfg`, `irq_cfg`.
- Important macros/constants: `_ASM_X86_IO_APIC_H`, `IOAPIC_MAP_ALLOC`, `IOAPIC_MAP_CHECK`, `IO_APIC_IRQ`, `io_apic_assign_pci_irqs`, `IO_APIC_IRQ`, `io_apic_assign_pci_irqs`, `setup_ioapic_ids_from_mpc`, `nr_ioapics`, `gsi_top`, `native_io_apic_read`, `native_restore_boot_irq_mode`

## Control Flow
Platform code enumerates or registers IO-APICs, creates mappings, programs route entries, and later saves/restores or disables support through the exported helpers; no-IOAPIC builds collapse to stubs and constants.

## Dependencies
- Direct includes: `<linux/types.h>`, `<asm/mpspec.h>`, `<asm/apicdef.h>`, `<asm/irq_vectors.h>`, `<asm/x86_init.h>`.
- Build signal from the file itself: approximately 218 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Central to x86 interrupt routing: MP-table parsing, IO-APIC initialization, GSI lookup, PCI IRQ assignment, suspend/resume save-restore, and hierarchy IRQ domains all depend on it.

## Risks
Route entries, pin numbering, and GSI mappings are architecture-global interrupt contracts. Bugs misroute interrupts or break resume on real hardware.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
