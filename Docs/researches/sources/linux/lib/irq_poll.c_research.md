# Research: sources/linux/lib/irq_poll.c

## Purpose
This file implements IRQ polling support for block-layer style completion polling. It provides a softirq-driven polling loop similar to NAPI, with per-CPU pending lists and driver-provided poll callbacks.

## Important APIs and Data Structures
- `irq_poll_init()` initializes a `struct irq_poll` with weight and callback.
- `irq_poll_sched()` schedules an instance on the current CPU list and raises `IRQ_POLL_SOFTIRQ`.
- `irq_poll_complete()` marks polling complete from driver code.
- `irq_poll_disable()` and `irq_poll_enable()` coordinate temporary shutdown and reactivation.
- `irq_poll_softirq()` is the softirq handler.
- `blk_cpu_iopoll` is a per-CPU list of scheduled poll objects, and `irq_poll_budget` bounds total work.

## Control Flow
Scheduling checks disable and scheduled bits, disables local IRQs, appends the poll object to the per-CPU list, and raises the softirq. The softirq loops over the local list until budget or time is exhausted, temporarily reenables IRQs around the driver callback, subtracts completed work, and either completes disabled objects or rotates fully consumed objects to the tail. CPU hotplug splices a dead CPU's list into the current CPU and re-raises the softirq.

## Dependencies
The implementation depends on kernel list, softirq, CPU hotplug, bit operations, jiffies timing, and sleep helpers through headers such as `<linux/interrupt.h>`, `<linux/cpu.h>`, `<linux/irq_poll.h>`, and `<linux/delay.h>`.

## Integration Points
Block drivers and related subsystems embed `struct irq_poll`, initialize it with their poll function, schedule it when completions are pending, and call `irq_poll_complete()` when work drops below weight. The setup function registers `IRQ_POLL_SOFTIRQ` and a CPUHP dead-state callback at subsystem init.

## Risks
Driver callbacks must respect ownership rules: if they consume full weight, the core still owns list placement. `irq_poll_disable()` waits with `msleep(1)` until scheduled state can be acquired, so misuse can stall shutdown paths. List operations assume local IRQ rules and per-CPU scheduling invariants; cross-CPU manipulation outside the API would corrupt state.

## Test/Build Signals
The file is initialized by `subsys_initcall(irq_poll_setup)`. Runtime signals include softirq processing, CPU hotplug list migration, and block driver polling tests. There are no local unit tests.
