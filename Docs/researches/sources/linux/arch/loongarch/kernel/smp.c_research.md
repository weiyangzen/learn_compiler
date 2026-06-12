# Research: sources/linux/arch/loongarch/kernel/smp.c

## Purpose
Implements LoongArch SMP topology mapping, IPI transport, secondary CPU boot and hotplug, stop-machine style CPU shutdown, and TLB shootdown helpers.

## Important APIs/data structures
- CPU mapping arrays `__cpu_number_map` and `__cpu_logical_map`.
- Topology masks `cpu_sibling_map`, `cpu_llc_shared_map`, `cpu_core_map`, and `cpu_foreign_map`.
- `struct smp_ops mp_ops` abstracts IPI initialization and send methods.
- Secondary boot handshake uses `struct secondary_data cpuboot_data`, completions `cpu_starting`/`cpu_running`, and per-CPU `cpu_state`.

## Control flow
- Early setup from FDT maps physical CPU IDs to logical CPUs, seeds node mappings, detects available CPUs, and installs paravirtual IPI overrides if available.
- `smp_prepare_boot_cpu()` and `smp_prepare_cpus()` initialize boot-CPU NUMA/topology state, local CPU context, and shared maps before generic SMP startup.
- `__cpu_up()` mails the secondary entry address and stack metadata to a target CPU, sends the boot IPI, and waits for startup completions.
- `start_secondary()` synchronizes the counter, sets per-CPU offset, probes the CPU, initializes timer and secondary state, publishes topology, notifies generic hotplug code, marks itself online, and enters idle.
- IPI handlers clear mailbox state and dispatch reschedule, call-function, irq-work, and vector-clear actions.
- Hotplug disable paths remove topology/node membership, migrate IRQs, clear interrupt masks, and transition the CPU into an idle mailbox polling loop.
- TLB helpers choose local flush vs broadcast invalidation depending on mm sharing and CPU context ownership.

## Dependencies
- ACPI/FDT topology parsing, NUMA helpers, timer sync from `time.c`, paravirtual hooks from `paravirt.c`, and generic scheduler/hotplug/IRQ core.
- Mailbox and IOCSR register definitions supplied by platform headers.

## Integration points
- Central SMP backend for scheduler IPIs, hotplug, per-CPU timer start, and cross-CPU TLB maintenance.
- Exports several topology and TLB symbols used elsewhere in the kernel.

## Risks
- Logical/physical CPU mapping must remain consistent across boot, hotplug, and NUMA code.
- Secondary CPU startup depends on firmware mailbox behavior and exact entry sequencing.
- TLB shootdown optimizations that zero remote `cpu_context()` values are subtle and must stay aligned with MMU context code.

## Test/build signals
- Boot logs show detected CPU count and CPU boot progress.
- Practical signals include successful multi-core bring-up, functioning IPIs, CPU hotplug, and correct cross-CPU TLB invalidation under memory-management stress.
