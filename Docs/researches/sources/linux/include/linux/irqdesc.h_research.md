# Research: sources/linux/include/linux/irqdesc.h

## Purpose
This header defines the generic IRQ descriptor, the core per-Linux-IRQ object that ties irq data, flow handlers, installed actions, statistics, locking, affinity metadata, proc/sysfs/debugfs state, and threaded-handler accounting together.

## Important APIs and Data Structures
Key structures are `struct irqstat`, `struct irq_redirect`, and `struct irq_desc`. Helpers include `irq_desc_kstat_cpu()`, `irq_data_to_desc()`, descriptor accessors, `generic_handle_irq_desc()`, `handle_irq_desc()`, `generic_handle_irq()`, domain handle helpers, `irq_desc_has_action()`, locked handler/chip setters, status tests, and lockdep class setters.

## Control Flow
IRQ dispatch resolves a Linux IRQ to an `irq_desc`, then invokes `desc->handle_irq(desc)`. Setup paths install chips, handlers, action chains, and status flags. SMP paths may use `irq_redirect` to run a handler on an affinity-valid CPU.

## Dependencies
The header depends on irq work, kobjects, mutexes, RCU, wait queues, irq core types from `irq.h`, and conditional procfs, debugfs, PM sleep, sparse IRQ, and software resend support.

## Integration Points
It integrates request/free IRQ paths, `/proc/interrupts`, sysfs/debugfs IRQ visibility, IRQ domains, flow handlers, threaded IRQs, CPU affinity, and generic interrupt dispatch.

## Risks
Many fields are core-internal and guarded by descriptor locks or RCU. Direct manipulation outside core helpers can break action lifetime, threaded handler synchronization, or status accounting.

## Test/Build Signals
Builds should cover sparse and non-sparse IRQ modes. Tests should verify descriptor allocation, request/free action state, generic handling, threaded handler synchronization, proc/debugfs visibility, and affinity redirection.
