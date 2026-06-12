# Research: sources/linux/arch/x86/include/asm/irqdomain.h

## Purpose
Declares x86 IRQ-domain helpers and IOAPIC-domain configuration types, including helpers for firmware spec classification and PCI MSI domain creation.

## Important APIs/Data Structures
- Exported or inline routines: `x86_fwspec_is_ioapic`, `x86_fwspec_is_hpet`, `mp_irqdomain_ioapic_idx`, `x86_create_pci_msi_domain`, `native_create_pci_msi_domain`
- Key data structures: structs `irq_alloc_info`, `device_node`, `irq_data`, `ioapic_domain_cfg`, `irq_domain`; enums `<anonymous>`, `ioapic_domain_type`.
- Important macros/constants: `_ASM_IRQDOMAIN_H`, `native_create_pci_msi_domain`, `x86_pci_msi_default_domain`

## Control Flow
Firmware parsing code asks whether a fwspec targets IOAPIC or HPET, domain users configure `struct ioapic_domain_cfg`, and MSI setup invokes the exported creation helper or its stubbed fallback.

## Dependencies
- Direct includes: `<linux/irqdomain.h>`, `<asm/hw_irq.h>`.
- Build signal from the file itself: approximately 64 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Connects generic IRQ-domain code to x86-specific IOAPIC, HPET, and PCI-MSI routing decisions.

## Risks
Domain classification mistakes route interrupts through the wrong domain type or break MSI setup on affected systems.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
