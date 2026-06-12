# Research: sources/linux/drivers/cpufreq/powernv-trace.h

## Purpose
- Defines the `powernv_throttle` tracepoint used by the POWERNV cpufreq driver to record chip throttling transitions.

## Important APIs/Data Structures
- `TRACE_EVENT(powernv_throttle, ...)` with fields `chip_id`, `reason`, and `pmax`.
- The tracepoint prints `Chip %d Pmax %d %s`.

## Control Flow
- The header is passive until included with `CREATE_TRACE_POINTS`.
- `powernv-cpufreq.c` emits this trace when firmware throttling starts or ends for a chip.

## Dependencies
- Linux tracepoint infrastructure from `<linux/tracepoint.h>` and `<linux/trace_events.h>`.
- The cpufreq driver that includes it and supplies the runtime arguments.

## Integration Points
- Included by `powernv-cpufreq.c` with `CREATE_TRACE_POINTS` to generate the tracepoint implementation.
- Makes throttle-state transitions visible to tracing tools without changing the cpufreq control path.

## Risks
- Tracepoint format changes would affect external tooling that consumes POWER throttling traces.
- The trace only reflects events the driver chooses to emit, so it is observational rather than authoritative firmware state.

## Test/Build Signals
- Build-time signal is successful tracepoint generation from `define_trace.h`.
- Runtime signal is the presence of a `power:powernv_throttle` event stream in tracing infrastructure.
