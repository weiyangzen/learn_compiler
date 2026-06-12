# Research: sources/llvm-project/lldb/source/API/SBWatchpointOptions.cpp

## Purpose

`SBWatchpointOptions.cpp` implements the public options object used to describe requested watchpoint access modes. It records read watching and distinguishes disabled, always-write, and modify-only write watching.

## Important APIs and Data Structures

- `WatchpointOptionsImpl` stores three booleans: `m_read`, `m_write`, and `m_modify`.
- `SBWatchpointOptions` owns `std::unique_ptr<WatchpointOptionsImpl> m_opaque_up`.
- Public methods include `SetWatchpointTypeRead()`, `GetWatchpointTypeRead()`, `SetWatchpointTypeWrite()`, and `GetWatchpointTypeWrite()`.
- Copy construction and assignment use the shared `clone()` helper from `Utils.h`.

## Control Flow

Construction creates default disabled read/write state. Copy and assignment deep-copy the implementation. Setting write mode makes the `m_write` and `m_modify` states mutually exclusive: modify mode clears always-write, always-write clears modify, and disabled clears both. The getter maps those booleans back to `WatchpointWriteType`.

## Dependencies

The file depends on `SBWatchpointOptions`, `Watchpoint` enum definitions, instrumentation, and `Utils.h` clone helpers.

## Integration Points

These options are consumed by watchpoint creation APIs that need a compact public representation of read/write/modify watch behavior. They are part of the public API layer and mirror internal LLDB watchpoint type flags.

## Risks

Public setters do not instrument every call in this file, unlike many SB APIs. The implementation assumes `m_opaque_up` is always non-null. Since write and modify are mutually exclusive, callers expecting read plus modify semantics must set read separately and write mode to modify.

## Test/Build Signals

Build signals include successful API compilation with watchpoint enums and `Utils.h`. Runtime signals include default disabled state, read setter round trips, write-mode transitions clearing the previous mode, copy/assignment independence, and watchpoint creation honoring the selected access modes.
