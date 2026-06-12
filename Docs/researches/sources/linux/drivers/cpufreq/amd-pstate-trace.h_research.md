# Research: sources/linux/drivers/cpufreq/amd-pstate-trace.h

## Purpose
`amd-pstate-trace.h` defines the AMD P-state trace events used to observe performance hint updates, EPP changes, and CPPC REQ2 floor-performance programming.

## Important APIs/data structures
- Trace system metadata:
  - `TRACE_SYSTEM amd_cpu`
  - `TRACE_INCLUDE_FILE amd-pstate-trace`
- Event definitions:
  - `TRACE_EVENT(amd_pstate_perf, ...)`
  - `TRACE_EVENT(amd_pstate_epp_perf, ...)`
  - `TRACE_EVENT(amd_pstate_cppc_req2, ...)`
- Each event defines:
  - `TP_PROTO(...)`
  - `TP_ARGS(...)`
  - `TP_STRUCT__entry(...)`
  - `TP_fast_assign(...)`
  - `TP_printk(...)`

## Control flow
- This header does not drive execution directly; it describes event schemas that `amd-pstate.c` emits on hot paths.
- `amd_pstate_perf` captures min/desired/max performance hints plus sampled APERF/MPERF/TSC and fast-switch state.
- `amd_pstate_epp_perf` captures CPU ID, highest perf, EPP, min/max perf, boost state, and whether the request changed.
- `amd_pstate_cppc_req2` captures floor performance writes and associated error code.

## Dependencies
- Uses cpufreq types and Linux tracepoint infrastructure.
- Final trace code emission depends on `amd-pstate-trace.c` defining `CREATE_TRACE_POINTS`.

## Integration points
- `amd-pstate.c` conditionally checks `trace_..._enabled()` and emits these events around MSR/shared-memory updates.
- The events are intended for ftrace/perf-style observability rather than policy control.

## Risks
- Event field layouts must stay synchronized with the producer logic in `amd-pstate.c`.
- Because some events are emitted in hot transition paths, unnecessary trace enablement can add runtime overhead.

## Test/build signals
- Inclusion pattern ends with `#include <trace/define_trace.h>`, which is the standard kernel signal that the file is a trace-event definition header.
- Build failures here usually indicate mismatched event syntax or multiple inconsistent include paths.
