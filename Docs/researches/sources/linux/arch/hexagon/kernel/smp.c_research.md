# Research: sources/linux/arch/hexagon/kernel/smp.c

## Purpose
This file implements Hexagon symmetric multiprocessing support on top of the VM interrupt model. It handles CPU bring-up, interprocessor interrupts, stop and reschedule messages, and CPU mask coordination for the architecture.

## Important APIs/Data Structures
The local state holder is `struct ipi_data`, and key entry points are `handle_ipi()`, `send_ipi()`, `start_secondary()`, `__cpu_up()`, `smp_prepare_cpus()`, `smp_cpus_done()`, `arch_smp_send_reschedule()`, `smp_send_stop()`, `arch_send_call_function_single_ipi()`, `arch_send_call_function_ipi_mask()`, and `smp_start_cpus()`. The code defines `BASE_IPI_IRQ` and uses enum `ipi_message_type` cases such as timer, call-function, CPU-stop, and reschedule.

## Control Flow
Incoming IPI interrupts are decoded in `handle_ipi()`, which drains pending operations and dispatches behavior per message type. CPU bring-up flows from `smp_prepare_cpus()` and `__cpu_up()` into `start_secondary()`, while outbound work uses `send_ipi()` to set per-CPU pending bits and trigger the corresponding IRQ.

## Dependencies
The file depends on generic SMP, percpu, CPU hotplug, scheduler MM, spinlock, interrupt, and memory-type headers plus the Hexagon VM interrupt interfaces. It builds on the IRQ foundation established in `irq_cpu.c`.

## Integration Points
Timer broadcast support links to `kernel/time.c`, call-function and reschedule IPIs integrate with the generic SMP core, and shutdown paths interact with `reset.c`. The VM interrupt backend means this file also depends conceptually on low-level VM operations exposed elsewhere in the architecture tree.

## Risks
IPI bookkeeping bugs can deadlock CPUs, lose reschedule events, or leave secondary CPUs half-started. Because bring-up and stop paths interact with scheduler and interrupt context, ordering errors are especially difficult to debug.

## Test/Build Signals
This file builds only when `CONFIG_SMP` is enabled. Runtime signals include successful secondary CPU online transitions, working cross-CPU function calls, timer IPIs, and clean CPU stop behavior during shutdown.
