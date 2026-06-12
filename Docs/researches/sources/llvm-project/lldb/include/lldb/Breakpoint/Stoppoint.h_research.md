# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/Stoppoint.h

## Purpose
Declares the abstract base for logical stop-point objects that have an ID and enabled state, such as `Breakpoint`.

## Important APIs/Data Structures
`Stoppoint` stores `lldb::break_id_t m_bid`. It requires derived classes to implement `Dump`, `IsEnabled`, and `SetEnabled`, and provides `GetID`/`SetID`.

## Control Flow
Derived stop-point objects are assigned IDs by their owning lists and expose common enable/disable behavior through this interface.

## Dependencies
Depends on `UserID`, LLDB private declarations, `Stream`, and breakpoint ID types.

## Integration Points
`Breakpoint` derives from this base. Command and list code can rely on uniform ID/enabled semantics for logical breakpoints.

## Risks
The base uses breakpoint ID types, so it is not a generic watchpoint-site base. Derived classes must implement enable behavior consistently with process site state.

## Test/Build Signals
Compile signals come from breakpoint class inheritance. Runtime behavior is covered indirectly by breakpoint ID assignment and enable/disable tests.
