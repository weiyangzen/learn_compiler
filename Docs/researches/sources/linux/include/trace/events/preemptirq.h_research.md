# Research: sources/linux/include/trace/events/preemptirq.h

## Purpose
Defines `preemptirq` tracepoints for IRQ and preemption enable/disable timing when `CONFIG_PREEMPTIRQ_TRACEPOINTS` is enabled.

## Important APIs/Data Structures
`DECLARE_EVENT_CLASS(preemptirq_template)` backs `irq_disable`, `irq_enable`, `preempt_disable`, and `preempt_enable` depending on `CONFIG_TRACE_IRQFLAGS` and `CONFIG_TRACE_PREEMPT_TOGGLE`. Events capture caller parent IP and timing fields.

## Control Flow
Low-level IRQ/preemption instrumentation emits events at state toggles. The event class stores instruction addresses and latency/timestamp context for later symbolization.

## Dependencies
Includes `linux/ktime.h`, `linux/tracepoint.h`, `linux/string.h`, and `asm/sections.h`; the whole header is conditional on preemptirq tracepoint support.

## Integration Points
The tracepoints support latency and critical-section analysis by correlating periods with interrupts or preemption disabled.

## Risks
Instrumentation touches very hot low-level paths and can perturb latency. Address fields require symbolization and can expose kernel layout. Event availability is configuration-dependent.

## Test/Build Signals
Build validation requires enabled preemptirq trace configs. Runtime signals are disable/enable pairs with symbolizable caller addresses during latency tracing.
