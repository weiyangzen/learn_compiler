# Research: sources/linux/include/trace/events/iocost.h

## Purpose
`iocost.h` defines blk-iocost tracepoints for iocg state changes, in-use adjustments, virtual-rate changes, and debt forgiveness.

## Important APIs/data structures
- `TRACE_SYSTEM` is `iocost`.
- Trace events: `iocost_ioc_vrate_adj`, `iocost_iocg_forgive_debt`, `iocost_iocg_activate`, `iocost_iocg_idle`, `iocost_inuse_shortage`, `iocost_inuse_transfer`, `iocost_inuse_adjust`
- Event classes/templates: `iocost_iocg_state`, `iocg_inuse_update`
- Event classes include device name, cgroup path, timing/vtime fields, weights, active/inuse metrics, debt, delays, vrate, and shortage/transfer/adjustment values.

## Control flow
The IO cost controller emits traces as cgroups activate/idle, inuse is redistributed, virtual rate is adjusted, and debt is forgiven.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; relies on blk-iocost structures and helper formatting such as `ioc_name()` and cgroup paths.

## Integration points
Used by block cgroup IO controller diagnostics to explain throttling, weight distribution, and cost model changes.

## Risks
Cgroup path strings and controller internals can change while tracing; values are meaningful only with blk-iocost model context.

## Test/build signals
Build signal is iocost tracepoint compatibility; runtime signal is `events/iocost/*` under cgroup IO pressure.
