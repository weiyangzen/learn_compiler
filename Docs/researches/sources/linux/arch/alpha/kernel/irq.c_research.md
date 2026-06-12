# Research: sources/linux/arch/alpha/kernel/irq.c

## Purpose
This file contains Alpha-generic IRQ bookkeeping and dispatch helpers above the chipset-specific interrupt-controller code. It tracks bad IRQ statistics, exposes `/proc/interrupts` architecture fields, optionally distributes IRQ affinity on SMP, and routes a resolved IRQ number into the generic Linux IRQ core.

## Important APIs/Data Structures
- `irq_err_count` and per-CPU `irq_pmi_count`: architecture interrupt statistics.
- `ack_bad_irq()`: bad-IRQ accounting/logging hook.
- `irq_select_affinity()`: SMP helper that chooses a CPU for IRQ affinity when the chip supports it.
- `arch_show_interrupts()`: Alpha-specific extension for `/proc/interrupts`.
- `handle_irq(int irq)`: common IRQ dispatch entry after a chipset-specific front-end has resolved the IRQ number.

## Control Flow
Chipset front-ends call `handle_irq()` with a Linux IRQ number. The function validates the descriptor, limits invalid-interrupt logging via `MAX_ILLEGAL_IRQS`, enters IRQ context with `irq_enter()`, calls `generic_handle_irq_desc()`, and exits via `irq_exit()`. On SMP builds, `irq_select_affinity()` rotates through possible CPUs that are present in `irq_default_affinity`, updates the descriptor affinity mask, and calls the chip’s `irq_set_affinity` op unless the user already pinned the IRQ.

## Dependencies
- Generic IRQ core facilities from `<linux/irq.h>`, `<linux/interrupt.h>`, and related kernel headers.
- Architecture declarations from `"irq_impl.h"`.
- CPU topology/state via `cpu_possible()`, `for_each_online_cpu()`, and `cpu_data`.

## Integration Points
- All chipset-specific dispatchers such as `irq_i8259.c`, `irq_pyxis.c`, and `irq_srm.c` funnel resolved IRQs into `handle_irq()`.
- `/proc/interrupts` output incorporates this file’s `arch_show_interrupts()`.
- Perf/NMI accounting is shared with `irq_alpha.c`.

## Risks
- Invalid IRQ validation compares against `ACTUAL_NR_IRQS`; wrong front-end numbering can produce dropped interrupts.
- Affinity selection is simplistic round-robin and does not consider NUMA/topology locality.
- Excessive invalid-interrupt storms are only logged up to a fixed threshold, potentially obscuring persistent front-end bugs after the first few messages.

## Test/Build Signals
- Build signals: standard Alpha IRQ symbols must link against the generic IRQ core.
- Runtime signals: `/proc/interrupts` includes `PMI` and `ERR` lines; invalid IRQs produce critical kernel messages.
- No local tests exist; validation is functional interrupt delivery and sane accounting across Alpha platforms.
