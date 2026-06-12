# Research: sources/linux/kernel/trace/trace_preemptirq.c

## Purpose

This file defines tracepoints and exported hooks for hard IRQ and preemption enable/disable transitions. It bridges low-level IRQ/preempt state changes to trace events, lockdep, and the irqsoff/preemptoff latency tracers.

## Important APIs and Data Structures

- `CREATE_TRACE_POINTS` instantiates `trace/events/preemptirq.h` tracepoints.
- The local `trace(point, args)` macro either directly calls tracepoints on noinstr-aware architectures or wraps tracepoint calls with RCU watching for older idle paths.
- Per-CPU `tracing_irq_cpu` tracks whether hard IRQ tracing currently considers the CPU to be in IRQs-off state.
- Exported IRQ hooks are `trace_hardirqs_on_prepare()`, `trace_hardirqs_on()`, `trace_hardirqs_off_finish()`, and `trace_hardirqs_off()`.
- Preemption hooks are `trace_preempt_on()` and `trace_preempt_off()` when `CONFIG_TRACE_PREEMPT_TOGGLE` is enabled.

## Control Flow

On IRQ disable, `trace_hardirqs_off()` first notifies lockdep, then if the per-CPU state was not already off, sets it, calls `tracer_hardirqs_off()`, and emits the `irq_disable` tracepoint. `trace_hardirqs_off_finish()` performs the tracing half without lockdep for low-level entry code. On IRQ enable, the prepare/full variants emit `irq_enable`, call `tracer_hardirqs_on()`, and clear the per-CPU state; the full variant then calls lockdep hardirq-on helpers. Preempt transitions simply emit `preempt_enable`/`preempt_disable` tracepoints and call the corresponding latency-tracer hooks.

## Dependencies

The implementation depends on `trace/events/preemptirq.h`, trace core latency hooks declared in `trace.h`, lockdep IRQ state APIs, RCU/context tracking helpers for idle cases, hardirq/NMI detection, ftrace caller address macros, and kprobe no-probe annotations. Config gates include `CONFIG_TRACE_IRQFLAGS`, `CONFIG_TRACE_PREEMPT_TOGGLE`, and `CONFIG_ARCH_WANTS_NO_INSTR`.

## Integration Points

Low-level architecture and scheduler code call these exported functions when IRQ or preempt state changes. The file integrates with tracepoint consumers, lockdep, and `trace_irqsoff.c` via `tracer_hardirqs_*` and `tracer_preempt_*`. `NOKPROBE_SYMBOL` annotations keep kprobes from instrumenting sensitive state-transition hooks.

## Risks

- Incorrect per-CPU state handling can emit duplicate IRQ events or miss enable/disable transitions.
- RCU handling in idle paths is architecture-dependent; calling regular tracepoints while RCU is not watching would be unsafe.
- Ordering with lockdep is intentional and differs between full and prepare/finish variants; changing it can break low-level entry assumptions.

## Test and Build Signals

Build coverage should include IRQ flags tracing, preempt toggle tracing, and noinstr-aware versus legacy RCU wrapping configurations. Runtime signals include `irq_enable`, `irq_disable`, `preempt_enable`, and `preempt_disable` tracepoint events; correct irqsoff/preemptoff tracer behavior; and no lockdep or RCU warnings from idle/entry paths.
