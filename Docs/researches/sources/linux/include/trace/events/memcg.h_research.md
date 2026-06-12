# Research: sources/linux/include/trace/events/memcg.h

## Purpose
`memcg.h` defines memory cgroup tracepoints for rstat state/event accounting and stats flushes.

## Important APIs/data structures
- `TRACE_SYSTEM` is `memcg`.
- Trace events: `memcg_flush_stats`, `mod_memcg_state`, `mod_memcg_lruvec_state`, `count_memcg_events`
- Event classes/templates: `memcg_rstat_stats`, `memcg_rstat_events`
- Event classes record memcg id, item index, delta/count values, stats updates, force flag, and needs-flush state.

## Control flow
memcg code emits traces when state counters or lruvec state change, events are counted, and rstat stats are flushed.

## Dependencies
- Direct includes: `linux/memcontrol.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/memcontrol.h` and `linux/tracepoint.h`; payloads depend on memcg ids and rstat accounting.

## Integration points
Used to diagnose cgroup memory accounting, stat propagation, and flush pressure.

## Risks
Item indexes require memcg/vmstat enum context; frequent accounting updates can be high-volume.

## Test/build signals
Build validates memcg tracepoint users; runtime signal is `events/memcg/*` under cgroup memory activity.
