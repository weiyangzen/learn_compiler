# Research: sources/linux/arch/alpha/kernel/smp.c

## Purpose
This file implements Alpha SMP bring-up, inter-processor messaging, and TLB/icache shootdown behavior. It is the architecture-specific layer beneath the generic Linux SMP APIs for Alpha systems.

## Important APIs/Data Structures
`cpu_data[NR_CPUS]` stores per-CPU Alpha state and is exported. `ipi_data[]` holds pending bitmask messages, with message kinds defined by `enum ipi_message_type` as reschedule, call-function, and CPU-stop requests. Major entry points are `setup_smp()`, `smp_prepare_cpus()`, `__cpu_up()`, `smp_callin()`, `handle_ipi()`, `arch_smp_send_reschedule()`, `smp_send_stop()`, and the TLB helpers `flush_tlb_all()`, `flush_tlb_mm()`, `flush_tlb_page()`, `flush_tlb_range()`, and `flush_icache_user_page()`.

## Control Flow
Boot discovery starts in `setup_smp()`, which walks HWRPB CPU descriptors, counts present processors, and marks them possible/present. Bringing up a secondary CPU flows through `smp_boot_one_cpu()`, which delegates to `secondary_cpu_start()`, seeds the target CPU’s HWPCB and restart vectors in the HWRPB, sends startup console messages if needed, and waits for `smp_secondary_alive`.

The secondary CPU enters C code in `smp_callin()`. It initializes local CPU data, acknowledges its arrival, optionally calls a machine-vector `smp_callin` hook, and joins the scheduler.

At runtime, `send_ipi_message()` sets message bits in `ipi_data` and triggers the platform’s IPI mechanism. `handle_ipi()` consumes those bits and dispatches reschedule, generic call-function, or stop actions. TLB and icache maintenance use a mix of local execution and `smp_call_function()` to broadcast the appropriate invalidation helper to other CPUs.

## Dependencies
The file depends on HWRPB CPU records, Alpha MMU/TLB helpers, scheduler and CPU hotplug infrastructure, generic SMP call-function support, and machine-vector hooks for board-specific startup behavior.

## Integration Points
It is called from `setup_arch()` during boot, exports data used by machine-check or MMU code, and underpins generic kernel cross-CPU services such as rescheduling, call-function IPIs, and memory-management shootdowns.

## Risks
SMP bring-up code is timing-sensitive and firmware-sensitive. Errors in HWRPB restart programming, IPI delivery, or shootdown sequencing can hang secondary CPUs or create stale address-space state. The console-assisted boot paths suggest support for systems where secondary startup diagnostics are fragile.

## Test/Build Signals
Strong runtime signals are successful multi-CPU boot, correct CPU counts, working cross-CPU function calls, reliable rescheduling IPIs, and absence of stale TLB/icache issues under SMP memory pressure. Exported symbols such as `cpu_data`, `smp_num_cpus`, and TLB helpers are also compile/link integration points.
