# Research: sources/linux/arch/arc/kernel/smp.c

## Purpose
Implements ARC generic SMP boot coordination, CPU mask discovery, secondary bring-up, and message-based IPI handling.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Early boot parses possible CPUs from the DTB and lets platform code initialize shared SMP hardware. Secondary CPUs either wait on a wake flag or get platform-specific kicks, then call `start_kernel_secondary()`. Runtime IPIs accumulate per-CPU message bits, optionally coalesce transport interrupts, and are drained by a common ISR that dispatches reschedule, call-function, and stop messages.

## Dependencies
- Includes: <linux/spinlock.h>, <linux/sched/mm.h>, <linux/interrupt.h>, <linux/profile.h>, <linux/mm.h>, <linux/cpu.h>, <linux/irq.h>, <linux/atomic.h>

## Integration Points
Works with `plat_smp_ops` from platform code such as `mcip.c`, and with generic CPU-hotplug, scheduler, and call-function infrastructure.

## Risks
Bring-up and IPI code are concurrency-sensitive and hardware-facing. DT CPU masks, wake sequencing, and message coalescing must all align with platform behavior.

## Test/Build Signals
Relevant only on SMP builds, but then exercised during early boot, cross-CPU function calls, reschedule IPIs, and shutdown.
