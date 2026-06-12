# Research: sources/linux/arch/parisc/kernel/smp.c

## Purpose
Implements PARISC SMP bring-up, IPI transport, scheduler/call-function interrupts, and CPU hotplug teardown.

## Important APIs/Data Structures
- Functions: `ipi_init()`, `halt_processor()`, `ipi_interrupt()`, `ipi_send()`, `send_IPI_mask()`, `for_each_cpu()`, `send_IPI_single()`, `send_IPI_allbutself()`, `kgdb_roundup_cpus()`, `smp_send_all_nop()`, `arch_send_call_function_ipi_mask()`, `arch_send_call_function_single_ipi()`, `smp_cpu_init()`, `smp_callin()`, `smp_boot_one_cpu()`, `smp_prepare_boot_cpu()`.
- Key data structures: `enum ipi_message_type`, `struct cpuinfo_parisc`, `struct irq_desc`.
- Notable macros/constants: `smp_debug`.

## Control Flow
The boot CPU initializes per-CPU locks and releases secondaries through firmware-visible interrupts. Runtime cross-CPU work sets pending IPI bits under per-CPU locks and pokes the destination HPA. Shutdown removes topology, migrates IRQs, flushes local state, and synchronizes with firmware rendezvous.

## Dependencies
- Direct header dependencies include `<linux/types.h>`, `<linux/spinlock.h>`, `<linux/kernel.h>`, `<linux/module.h>`, `<linux/sched/mm.h>`, `<linux/init.h>`, `<linux/interrupt.h>`, `<linux/smp.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `smp_debug`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
