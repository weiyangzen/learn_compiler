# Research: sources/linux/drivers/hv/hv_trace_balloon.h

## Purpose
`hv_trace_balloon.h` declares the tracepoint used by the Hyper-V Dynamic Memory driver to report memory pressure and balloon/hot-add accounting.

## Important APIs/Data Structures
- `TRACE_SYSTEM hyperv` places the event in the Hyper-V trace system.
- `TRACE_EVENT(balloon_status)` captures available pages, committed pages, `vm_memory_committed`, pages currently ballooned, pages added by hot-add, and pages onlined from hot-add.
- `TRACE_INCLUDE_FILE hv_trace_balloon` configures trace generation for this header.

## Control Flow
The header contains tracepoint declarations. `hv_balloon.c` defines `CREATE_TRACE_POINTS` before including it, which instantiates the event. `post_status()` calls `trace_balloon_status()` before sending a pressure report to the host.

## Dependencies
It depends on Linux tracepoint infrastructure and on callers providing values with the expected integer widths. It is included by `hv_balloon.c`.

## Integration Points
The dynamic memory driver uses this event to expose the same accounting inputs it sends to Hyper-V for pressure decisions. Trace consumers can correlate ballooning, hot-add, and page onlining behavior without parsing debugfs output.

## Risks
The event is only as accurate as the counters provided by `hv_balloon.c`. Format changes can affect trace tooling. Because it is instantiated from `hv_balloon.c`, adding another `CREATE_TRACE_POINTS` inclusion would cause duplicate definitions.

## Test/Build Signals
Signals include successful `hv_balloon.c` build, tracefs visibility of `hyperv:balloon_status`, and event output during periodic dynamic-memory pressure reports.
