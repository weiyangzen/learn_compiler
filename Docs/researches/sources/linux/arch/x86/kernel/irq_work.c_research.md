# Research: sources/linux/arch/x86/kernel/irq_work.c

## Purpose
Implements the x86 arch hook for irq_work delivery via a dedicated local APIC system vector. It provides both the vector handler that drains pending irq_work callbacks and the self-IPI path used to raise that interrupt on the current CPU.

## Important APIs/Data Structures
- `sysvec_irq_work` is the APIC system-vector handler that EOIs, traces entry/exit, updates statistics, and runs pending irq_work callbacks.
- `arch_irq_work_raise()` sends `IRQ_WORK_VECTOR` to the current CPU when the architecture says interrupt-based delivery is available.

## Control Flow
When generic irq_work wants interrupt-driven delivery, `arch_irq_work_raise()` first checks `arch_irq_work_has_interrupt()`. If true, it self-sends the dedicated vector through the APIC and waits for ICR idle. When that vector arrives, `sysvec_irq_work` acknowledges the APIC, records tracing/statistics, executes `irq_work_run()`, and traces exit.

## Dependencies
Depends on LAPIC helpers, the generic irq_work framework, IDT system-vector entry macros, interrupt tracepoints, and the IRQ statistic counters defined elsewhere in x86 code.

## Integration Points
This file is the x86-specific implementation behind the generic irq_work infrastructure when local APIC delivery is available. Its vector is installed through the normal x86 IDT setup in `idt.c`.

## Risks
The code is short but latency-sensitive: if the vector is not installed or the APIC path is unavailable, irq_work falls back elsewhere and behavior changes. Waiting for ICR idle also assumes a sane APIC state, so APIC bring-up bugs can surface here.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_X86_LOCAL_APIC`. Runtime signals are visible `IWI` counters in `/proc/interrupts`, irq_work tracepoints, and successful draining of deferred irq_work callbacks.
