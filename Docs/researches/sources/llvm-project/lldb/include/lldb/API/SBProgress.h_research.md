# Research: sources/llvm-project/lldb/include/lldb/API/SBProgress.h

## Purpose
`SBProgress` lets SB clients report long-running work through LLDB's progress notification infrastructure. It sends initial, incremental, and completion updates tied to a debugger.

## Important APIs/Data Structures
Constructors accept title, details, debugger, and optionally total units. The public methods are move construction for non-SWIG builds, `Increment`, and `Finalize`. Copying is deleted. Internally it owns `std::unique_ptr<lldb_private::Progress>`.

## Control Flow
Clients construct a progress object at the start of work, call `Increment` as work advances, and either explicitly `Finalize` or rely on destruction for completion reporting.

## Dependencies
Includes `SBDebugger.h` and `SBDefines.h`; depends on private `Progress`.

## Integration Points
Integrates with debugger progress events, useful for symbol indexing, downloads, parsing, or other API-driven operations.

## Risks
RAII completion means lifetime matters. Forgetting to finalize may delay completion until destruction; moving objects must preserve exactly one active progress handle.

## Test/Build Signals
Tests should cover initial/progress/completion event emission, total-unit and indeterminate progress, explicit finalization, destruction finalization, and move-only behavior in C++ builds.
