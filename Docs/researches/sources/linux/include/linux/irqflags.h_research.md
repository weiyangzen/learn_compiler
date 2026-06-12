# Research: sources/linux/include/linux/irqflags.h

## Purpose
This header wraps architecture-local IRQ enable/disable/save/restore primitives with tracing, lockdep, and cleanup-guard support. It provides the common `local_irq_*()` and `raw_local_irq_*()` APIs used throughout the kernel.

## Important APIs and Data Structures
Important macros include `raw_local_irq_disable()`, `raw_local_irq_enable()`, `raw_local_irq_save()`, `raw_local_irq_restore()`, `raw_local_save_flags()`, `raw_irqs_disabled_flags()`, `local_irq_enable()`, `local_irq_disable()`, `local_irq_save()`, `local_irq_restore()`, `safe_halt()`, `irqs_disabled()`, and `irqs_disabled_flags()`. It declares lockdep and trace hooks plus cleanup guards `irq` and `irqsave`.

## Control Flow
Raw macros call architecture primitives directly with type checks. Traced `local_irq_*()` wrappers update hardirq tracing state around raw operations when `CONFIG_TRACE_IRQFLAGS` is enabled. Lockdep macros track hardirq/softirq contexts and timer/irq_work configuration.

## Dependencies
The header depends on `irqflags_types.h`, type checking, cleanup guard support, architecture `asm/irqflags.h`, percpu access, lockdep, and tracing configuration options.

## Integration Points
It is included by low-level assembly-facing headers and broad kernel code that manipulates local CPU interrupt state, including scheduler, locking, tracing, and entry/exit paths.

## Risks
Restoring bogus flags can enable interrupts unexpectedly; debug builds call `warn_bogus_irq_restore()`. Tracing wrappers must preserve architecture semantics or lockdep IRQ-state tracking becomes unreliable.

## Test/Build Signals
Builds should cover tracing enabled/disabled, prove-locking, PREEMPT_RT, and architectures with or without `CONFIG_TRACE_IRQFLAGS_SUPPORT`. Runtime signals include lockdep consistency, IRQ-off tracer accuracy, and correct guard-based restore behavior.
