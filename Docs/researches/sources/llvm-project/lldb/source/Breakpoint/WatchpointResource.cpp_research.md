# Research: sources/llvm-project/lldb/source/Breakpoint/WatchpointResource.cpp

## Purpose
This file implements hardware watchpoint resources: concrete address ranges that can back one or more logical watchpoints.

## Important APIs/Data Structures
`WatchpointResource` stores an auto-assigned resource ID, load address, byte size, read/write flags, and a mutex-protected collection of constituent `WatchpointSP` objects. `WatchpointCollection` is copied out for safe external iteration.

## Control Flow
Construction assigns the next resource ID and stores address, size, and access type. Accessors report address, size, type, and ID. Constituents can be added, removed, counted, checked by shared pointer or raw pointer, indexed, or copied. `ShouldStop` currently returns true unconditionally, with disabled code showing the intended future constituent polling model. `Dump` prints address and size.

## Dependencies
It depends on `WatchpointResource.h`, `Stream`, LLVM algorithms, mutexes, and watchpoint shared pointers.

## Integration Points
Watchpoint atomization creates these resources, process plugins install them in hardware, and `Watchpoint::DumpWithLevel` scans process resources to show which resources back a logical watchpoint.

## Risks
`GetNextID` uses a static counter without explicit synchronization. `GetConstituentAtIndex` asserts on invalid indexes but also guards by returning empty after the assertion path. `ShouldStop` does not yet evaluate constituent logical watchpoints, so higher-level stop handling must apply logical watchpoint behavior elsewhere.

## Test/Build Signals
This file is included in `lldbBreakpoint`. Tests should cover resource ID assignment, constituent add/remove/copy behavior, read/write type changes, address containment, and descriptions emitted from enabled watchpoints.
