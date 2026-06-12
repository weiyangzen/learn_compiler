# Research: sources/linux/arch/x86/include/asm/hw_irq.h

## Purpose
Defines the x86 interrupt-vector allocation data structures and declarations used to map Linux IRQs onto APIC vectors, IOAPIC pins, MSI descriptors, and related hierarchy-specific metadata.

## Important APIs/Data Structures
- Exported or inline routines: `irq_cfg`, `irqd_cfg`, `vector_schedule_cleanup`, `irq_complete_move`, `apic_ack_edge`, `lock_vector_lock`, `unlock_vector_lock`, `elcr_set_level_irq`
- Key data structures: structs `irq_data`, `pci_dev`, `msi_desc`, `ioapic_alloc_info`, `uv_alloc_info`, `irq_alloc_info`, `irq_cfg`, `irq_desc`; enums `irq_alloc_type`.
- Important macros/constants: `_ASM_X86_HW_IRQ_H`, `trace_irq_entries_start`, `VECTOR_UNUSED`, `VECTOR_SHUTDOWN`, `VECTOR_RETRIGGERED`

## Control Flow
IRQ-domain allocators fill `struct irq_alloc_info`, create or query `struct irq_cfg`, and later schedule cleanup or complete vector moves while per-CPU `vector_irq` arrays track live vector ownership.

## Dependencies
- Direct includes: `<asm/irq_vectors.h>`, `<linux/percpu.h>`, `<linux/profile.h>`, `<linux/smp.h>`, `<linux/atomic.h>`, `<asm/irq.h>`, `<asm/sections.h>`.
- Build signal from the file itself: approximately 135 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Sits below IRQ-domain hierarchy code, IOAPIC/MSI allocation, APIC cleanup, and per-CPU vector ownership tracking.

## Risks
Vector allocation bugs are systemic: they can route interrupts to the wrong CPU, leak vectors, or break hotplug and interrupt migration.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
