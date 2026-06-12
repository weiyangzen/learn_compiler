# Research: sources/linux/include/trace/events/maple_tree.h

## Purpose
`maple_tree.h` defines maple tree tracepoints for generic operations, reads, and writes over index ranges.

## Important APIs/data structures
- `TRACE_SYSTEM` is `maple_tree`.
- Trace events: `ma_op`, `ma_read`, `ma_write`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events record function name, min/max range, index/last values, node pointer, and operation-specific tree state.

## Control flow
Maple tree code emits operation/read/write events as users traverse or mutate tree nodes and ranges.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads come from maple tree internals and callers.

## Integration points
Helps debug VMA tree and other maple-tree users by tracing range lookups and mutations.

## Risks
Node pointers and range fields require knowledge of the owning data structure; tracing common tree operations can be noisy.

## Test/build signals
Build validates maple tree tracepoint call sites; runtime signal is `events/maple_tree/*` during VMA or other maple-tree operations.
