# Research: sources/llvm-project/lldb/source/Target/TraceCursor.cpp

## Purpose
`TraceCursor.cpp` implements common cursor helpers for traversing trace items. It stores execution context, direction, item-kind predicates, and trace-event stringification.

## Important APIs and data structures
- `TraceCursor` is constructed from a `ThreadSP` and stores an `ExecutionContextRef`.
- `SetForwards()` and `IsForwards()` control traversal direction.
- `IsError()`, `IsEvent()`, and `IsInstruction()` classify the current item through `GetItemKind()`.
- `GetEventTypeAsString()` and static `EventKindToString()` map `TraceEvent` enum values to display strings.

## Control flow
Construction builds an `ExecutionContext` from the thread shared pointer. Direction is a simple stored boolean. The item-kind helpers query virtual cursor state supplied by concrete trace cursor subclasses. Event stringification uses a fully covered switch and calls `llvm_unreachable` for impossible enum values.

## Dependencies
The file depends on `ExecutionContext`, `Trace`, LLDB trace item and event enums, and LLVM unreachable support.

## Integration points
Trace dumpers and trace plugins use `TraceCursor` as the common traversal interface. The execution context connects cursor items back to the traced thread, process, and target. The event names emitted here are reused by CLI and JSON trace dumping.

## Risks
The event switch must be updated whenever new `TraceEvent` values are added. Direction handling is only a stored flag here; concrete cursor implementations must honor it consistently in `Next()`, `Seek()`, and related movement APIs. The execution context is initialized from the thread at construction time, so callers should use a valid traced thread.

## Test/build signals
Tests should cover item-kind predicates, forward/backward flag persistence, event string mappings for every enum value, and dumper output that uses these strings. Build coverage is lightweight and should compile with Target trace headers.
