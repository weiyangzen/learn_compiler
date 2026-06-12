# Research: sources/linux/arch/loongarch/include/asm/irq.h

## Purpose
Defines the LoongArch-side contract for IRQ numbering and initialization. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: IRQ_STACK_SIZE, IRQ_STACK_START, NR_IRQS_LEGACY, NR_VECTORS, NR_LEGACY_VECTORS, AVEC_IRQ_SHIFT, AVEC_IRQ_BIT, AVEC_IRQ_MASK, AVEC_CPU_SHIFT, AVEC_CPU_BIT
- structs: acpi_vector_group, irq_domain, acpi_madt_lio_pic, acpi_madt_eio_pic, acpi_madt_ht_pic, acpi_madt_bio_pic, acpi_madt_msi_pic, acpi_madt_lpc_pic
- functions/hooks: on_irq_stack, get_percpu_irq, DECLARE_PER_CPU, spurious_interrupt, arch_trigger_cpumask_backtrace, complete_irq_moving, irq_create_mapping

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as on_irq_stack, get_percpu_irq, DECLARE_PER_CPU, spurious_interrupt, arch_trigger_cpumask_backtrace, complete_irq_moving. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/irqdomain.h>, <linux/irqreturn.h>, <asm-generic/irq.h>
- configuration toggles referenced directly: CONFIG_32BIT
- externally provided symbols: acpi_liointc, acpi_htintc, acpi_pchlpc, cpuintc_handle, liointc_handle, pch_lpc_handle

## Integration Points
Integrated by the interrupt and exception entry code, where the saved register frame, local IRQ state, vector dispatch, and deferred IRQ work all need a shared architecture vocabulary.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from architecture build coverage and from runtime fault, tracing, or interrupt paths reaching the expected handlers without corrupting the saved register frame.
