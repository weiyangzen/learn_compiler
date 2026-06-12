# Research: sources/linux/include/trace/events/kyber.h

## Purpose
`kyber.h` defines tracepoints for the Kyber block IO scheduler latency model, queue-depth adjustment, and throttling.

## Important APIs/data structures
- `TRACE_SYSTEM` is `kyber`.
- Trace events: `kyber_latency`, `kyber_adjust`, `kyber_throttled`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events record block device, scheduler domain, latency type, percentile ratios, sample count, target depth, async depth, and throttled domain.

## Control flow
Kyber emits latency samples/percentiles, depth adjustment decisions, and throttling events as it controls IO dispatch.

## Dependencies
- Direct includes: `linux/blkdev.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/blkdev.h` and `linux/tracepoint.h`; uses Kyber domain/type string lengths and block device identifiers.

## Integration points
Used by block-layer scheduler diagnostics to tune and explain Kyber behavior.

## Risks
Scheduler domains and latency percentiles need Kyber-specific interpretation; event volume follows IO rate.

## Test/build signals
Build validates Kyber tracepoint call sites; runtime signal is `events/kyber/*` when a queue uses the Kyber scheduler.
