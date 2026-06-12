# Research: sources/llvm-project/lldb/include/lldb/Target/TraceCursor.h

## Purpose

`TraceCursor.h` declares the abstract cursor interface for iterating through trace items: instructions, reconstruction errors, and non-instruction events.

## Important APIs and Data Structures

- `TraceCursor` stores an `ExecutionContextRef` captured from the backing thread and a traversal direction flag.
- Navigation APIs include `SetForwards()`, `IsForwards()`, `Next()`, `HasValue()`, `GoToId()`, `HasId()`, `GetId()`, and `Seek()`.
- Item APIs include `GetItemKind()`, `IsError()`, `GetError()`, `IsEvent()`, `GetEventType()`, `GetEventTypeAsString()`, `IsInstruction()`, `GetLoadAddress()`, `GetCPU()`, `GetHWClock()`, `GetWallClockTime()`, and `GetSyncPointMetadata()`.

## Control Flow

A cursor starts at the most recent item and iterates backward by default. Consumers must check `HasValue()` before reading item properties. Sequential traversal uses `Next()`, while tooling that needs random access can use plug-in-defined ids or `Seek()` from beginning/current/end origins.

## Dependencies

The header depends on LLDB private types, `ExecutionContext`, optional values, thread shared pointers, trace item/event enums, and address/cpu/user-id types.

## Integration Points

`Trace::CreateNewCursor()` returns cursor instances. `TraceDumper` and trace exporters consume cursors as architecture-agnostic trace streams.

## Risks

Id ordering and density are intentionally plug-in-specific, so clients must not assume ids are array indices. Some metadata calls may not be O(1), and the header advises using event notifications to avoid repeated expensive queries. Live cursor stability after process resume is plug-in-defined.

## Test/Build Signals

Signals include correct traversal direction, invalid cursor behavior after end-of-trace, random access by id/seek, accurate item kind discrimination, and metadata availability around CPU/HW-clock/sync events.
