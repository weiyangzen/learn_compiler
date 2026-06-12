# Research: sources/linux/include/trace/events/osnoise.h

## Purpose
Defines the `osnoise` trace system for operating-system noise, timer latency samples, interrupt/thread noise attribution, and threshold crossings.

## Important APIs/Data Structures
`osnoise_sample`, optional `timerlat_sample` under `CONFIG_TIMERLAT_TRACER`, `thread_noise`, `softirq_noise`, `irq_noise`, `nmi_noise`, and `sample_threshold`. The header defines `struct osnoise_sample` and timerlat context fields when needed.

## Control Flow
The tracer emits sample summaries and individual noise contributors. Assignments capture runtime, noise duration, interference count, CPU/thread context, interrupt vectors, softirq numbers, NMI counts, and threshold labels.

## Dependencies
Includes `linux/tracepoint.h`; timer-latency fields and events are guarded by `CONFIG_TIMERLAT_TRACER`.

## Integration Points
Used by kernel tracing latency tools to separate scheduler/thread, IRQ, softirq, and NMI contributions to observed OS noise under the `osnoise` namespace.

## Risks
High-frequency latency tracing can perturb the timings being measured. Optional timerlat support changes event availability. Names and vectors must be valid at trace time.

## Test/Build Signals
Build validation should cover timerlat-enabled and disabled configs. Runtime signals are `osnoise_sample` records with nonzero runtime/noise data and contributor events when interrupts or threads interfere.
