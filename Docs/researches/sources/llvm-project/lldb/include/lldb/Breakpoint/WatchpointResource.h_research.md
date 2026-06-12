# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/WatchpointResource.h

## Purpose
Declares a hardware watchpoint resource abstraction. A resource represents one aligned hardware-watchable memory region and can be shared by multiple user watchpoints.

## Important APIs/Data Structures
`WatchpointResource` stores resource ID, load address, size, read/write mode, constituent `WatchpointSP` vector, and mutex. APIs expose address/size/type, `SetType`, locking constituent iteration, `ShouldStop`, `Dump`, add/remove constituents, constituent count/index lookup, containment checks, copy of constituents, ID, address containment, and protected hit-count bumping.

## Control Flow
Watchpoint setup creates resources from atomization algorithms and adds user watchpoints as constituents. On a hardware hit, the resource asks constituents whether they should stop and bumps hit counts through stop-info coordination.

## Dependencies
Depends on `Iterable`, LLDB public watchpoint/resource IDs, mutexes, vectors, `Watchpoint`, `Stream`, and `StoppointCallbackContext`.

## Integration Points
Created by `WatchpointAlgorithms`, managed by process/target watchpoint resource code, and consumed by `StopInfoWatchpoint`.

## Risks
Shared resources may cover more bytes than an individual user watchpoint, so constituent filtering is essential. Add/remove and hit processing must hold the mutex consistently.

## Test/Build Signals
Hardware watchpoint tests involving unaligned or multi-byte ranges, shared resource tests, read/write mode tests, and hit-count tests validate this layer.
