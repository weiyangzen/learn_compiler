# Research: sources/linux/include/trace/events/intel_ifs.h

## Purpose
`intel_ifs.h` defines Intel In-Field Scan tracepoints for scan status and SBAF bundle/program status.

## Important APIs/data structures
- `TRACE_SYSTEM` is `intel_ifs`.
- Trace events: `ifs_status`, `ifs_sbaf`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `ifs_status` records batch, status, start, and stop; `ifs_sbaf` records status, batch, bundle, and program identifiers.

## Control flow
IFS code emits traces after scan operations or SBAF status collection to expose hardware self-test progress/results.

## Dependencies
- Direct includes: `linux/ktime.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/ktime.h` and `linux/tracepoint.h`; status values come from Intel IFS hardware/driver state.

## Integration points
Supports CPU self-test diagnostics and post-processing of Intel IFS scan batches.

## Risks
Status fields are hardware-specific bitmasks; without decoder context raw values can be hard to interpret.

## Test/build signals
Build validates trace prototypes; runtime signal is `events/intel_ifs/*` when IFS tests are run.
