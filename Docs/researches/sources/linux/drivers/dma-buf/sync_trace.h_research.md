# Research: sources/linux/drivers/dma-buf/sync_trace.h

## Purpose
`sync_trace.h` defines the tracepoint schema for software sync timeline state changes. It is a small tracing header used by `sw_sync.c` when timelines are signaled.

## Important APIs/Data Structures
- `TRACE_SYSTEM sync_trace`
- `TRACE_EVENT(sync_timeline, ...)`
  - records `timeline->name`
  - records `timeline->value`
- Includes `sync_debug.h` so the tracepoint can dereference `struct sync_timeline`.

## Control Flow
- `sw_sync.c` defines `CREATE_TRACE_POINTS` before including this header.
- When `sync_timeline_signal()` runs, it emits `trace_sync_timeline(obj)`.
- Trace infrastructure formats the event as `name=<timeline> value=<value>`.

## Dependencies
- Linux tracepoint framework.
- `struct sync_timeline` from the local sync debug header.

## Integration Points
- Direct producer: `sw_sync.c`.
- Consumers: generic kernel tracing tools that subscribe to the `sync_trace` event stream.

## Risks
- The tracepoint only captures name and value, so it is useful for progression analysis but not sufficient for per-fence diagnosis by itself.
- `TRACE_INCLUDE_PATH` is hard-coded relative to the driver tree, so build layout assumptions matter.

## Test/Build Signals
- Inclusion of `<trace/define_trace.h>` finalizes tracepoint generation.
- A successful kernel build with tracing enabled confirms header integration.
- Runtime validation would be the presence of the `sync_trace:sync_timeline` event.
