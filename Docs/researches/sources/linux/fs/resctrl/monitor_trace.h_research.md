# Research: sources/linux/fs/resctrl/monitor_trace.h

## Purpose
This header defines the resctrl tracepoint used by monitoring code to report LLC occupancy observations while RMIDs are in limbo waiting to become reusable.

## Important APIs and Data Structures
- `TRACE_SYSTEM resctrl` places the event under the resctrl tracing system.
- `TRACE_EVENT(mon_llc_occupancy_limbo, ...)` records `ctrl_hw_id`, `mon_hw_id`, `domain_id`, and `llc_occupancy_bytes`.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` allow `trace/define_trace.h` to generate tracepoint definitions when included by `monitor.c` with `CREATE_TRACE_POINTS`.

## Control Flow
The trace header is included by `monitor.c`. During `__check_limbo()`, after an occupancy read succeeds for an RMID index, monitor code emits `trace_mon_llc_occupancy_limbo()` with the decoded CLOSID/RMID pair, domain id, and current occupancy value. The event is passive unless tracing infrastructure enables it.

## Dependencies
It depends on Linux tracepoint infrastructure from `<linux/tracepoint.h>`. The fields mirror resctrl monitor identity concepts from `monitor.c` and architecture-specific RMID/CLOSID handling but do not include those definitions directly.

## Integration Points
The only integration in the listed files is `monitor.c`, which defines `CREATE_TRACE_POINTS` before including this header. Users and tests can observe the event through ftrace/perf tracepoint interfaces to diagnose RMID limbo behavior and threshold tuning.

## Risks
Tracepoint field names are user-visible ABI-like observability signals; renaming or retyping them can break scripts. The tracepoint is emitted inside limbo scanning, so excessive tracing could add overhead to RMID cleanup on systems with many domains or RMIDs.

## Test and Build Signals
Build success requires correct trace include path/name pairing and one translation unit defining tracepoints. Runtime validation is enabling the `resctrl:mon_llc_occupancy_limbo` event, freeing RMIDs into limbo, and observing records with plausible CLOSID/RMID/domain/occupancy values.
