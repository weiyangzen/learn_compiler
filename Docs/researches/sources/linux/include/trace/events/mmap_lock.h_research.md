# Research: sources/linux/include/trace/events/mmap_lock.h

## Purpose
`mmap_lock.h` defines mmap lock tracepoints for start/release and acquisition return status.

## Important APIs/data structures
- `TRACE_SYSTEM` is `mmap_lock`.
- Trace events: `mmap_lock_acquire_returned`, `mmap_lock_start_locking`, `mmap_lock_released`
- Event classes/templates: `mmap_lock`
- `mmap_lock` event class records mm pointer, memory cgroup id, and read/write mode; `mmap_lock_acquire_returned` adds success.

## Control flow
MM locking code emits start-locking before acquiring, acquire-returned after attempt completion, and released when unlocking.

## Dependencies
- Direct includes: `linux/memcontrol.h`, `linux/tracepoint.h`, `linux/types.h`, `trace/define_trace.h`
- Includes `linux/memcontrol.h`, `linux/tracepoint.h`, and `linux/types.h`; uses `cgroup_id_from_mm()`.

## Integration points
Used by mmap lock contention and latency analysis, with memcg id for workload attribution.

## Risks
mm pointers and memcg ids need correlation with task context; tracing a hot lock can be high-volume.

## Test/build signals
Build validates MM lock tracepoint users; runtime signal is `events/mmap_lock/*` during memory-map operations.
