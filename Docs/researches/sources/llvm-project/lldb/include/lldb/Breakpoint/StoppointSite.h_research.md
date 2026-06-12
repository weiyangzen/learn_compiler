# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/StoppointSite.h

## Purpose
Declares the abstract base for physical stop-point sites at load addresses. It covers common site identity, address, byte size, hardware requirement, and hit-count state.

## Important APIs/Data Structures
`StoppointSite` stores site ID, load address, hardware-required flag, byte size, and `StoppointHitCounter`. APIs include load-address getters/setters, byte size, hit count reset/read, `HardwareRequired`, pure `IsHardware`, virtual `ShouldStop` overloads, pure `Dump`, and `GetID`.

## Control Flow
Process-owned concrete sites are created with an address and byte size, updated if load addresses change, and queried during stop processing to decide whether a hit should stop.

## Dependencies
Depends on `StoppointHitCounter`, `UserID`, LLDB private declarations, and breakpoint-location collections for one `ShouldStop` overload.

## Integration Points
`BreakpointSite` and `Watchpoint` derive from this class. Stop-info code and process site lists rely on common address/ID/hit-count APIs.

## Risks
Default `ShouldStop` implementations return false, so derived classes must override the relevant overload. Hardware-required and actual-hardware state are distinct and must be interpreted carefully.

## Test/Build Signals
Physical breakpoint/watchpoint tests validate derived implementations. Header build failures affect process stop-site management broadly.
