# Research: sources/linux/arch/powerpc/include/asm/hardirq.h

## Purpose
Provides the PowerPC per-CPU hardirq accounting structure and a few arch-specific IRQ statistics hooks. It is mostly a data-contract header for interrupt accounting.

## Important APIs/Data Structures
- `irq_cpustat_t` stores per-CPU counters for softirqs, timer events, PMU interrupts, machine checks, spurious IRQs, resets, and optional watchdog/doorbell events.
- `irq_stat` exports the per-CPU storage.
- `ack_bad_irq()` reports an unexpected trap vector.
- `arch_irq_stat_cpu()` returns aggregated per-CPU interrupt statistics.

## Control Flow
- Interrupt handlers and accounting code update fields in `irq_stat`.
- Generic IRQ accounting queries `arch_irq_stat_cpu()` when presenting architecture-specific stats.
- `ack_bad_irq()` is the fallback path for impossible or unhandled IRQ vectors.

## Dependencies
- Depends on Linux IRQ and per-CPU infrastructure.
- Optional counters are gated by `CONFIG_PPC_WATCHDOG` and `CONFIG_PPC_DOORBELL`.

## Integration Points
- Generic hardirq accounting consumes `__ARCH_IRQ_STAT` and `__ARCH_IRQ_EXIT_IRQS_DISABLED`.
- PowerPC exception and interrupt paths increment the fields exported here.

## Risks
- Counter definitions must stay synchronized with the actual interrupt paths or proc/stat style reporting becomes misleading.
- Unexpected IRQs only log, so upstream code must ensure bad vectors are rare and diagnosable.

## Test/Build Signals
- Build coverage is broad because the type participates in all PowerPC IRQ builds.
- Runtime signals include interrupt statistics visibility and `unexpected IRQ trap` logs for bad vectors.
