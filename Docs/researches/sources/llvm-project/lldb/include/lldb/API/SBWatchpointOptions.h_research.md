# Research: sources/llvm-project/lldb/include/lldb/API/SBWatchpointOptions.h

## Purpose
`SBWatchpointOptions` configures read/write behavior when creating watchpoints. It is a small option wrapper for watchpoint access type selection.

## Important APIs/Data Structures
The API includes construction/copy/assignment/destructor, `SetWatchpointTypeRead`, `GetWatchpointTypeRead`, `SetWatchpointTypeWrite`, and `GetWatchpointTypeWrite`. It wraps `std::unique_ptr<lldb_private::WatchpointOptionsImpl>`.

## Control Flow
Clients set read and write options, then pass the object to watchpoint creation APIs such as value or target watch workflows.

## Dependencies
Includes `SBDefines.h`; uses `lldb::WatchpointWriteType` and private watchpoint options implementation.

## Integration Points
Complements `SBWatchpoint` and watchpoint creation paths on `SBTarget`/`SBValue`.

## Risks
Not all targets support all read/write watchpoint combinations. The write type enum must align with architecture and process plugin capabilities.

## Test/Build Signals
Tests should cover default options, read flag round-trip, each write type, copy/assignment behavior, and actual watchpoint creation behavior on supported hardware.
