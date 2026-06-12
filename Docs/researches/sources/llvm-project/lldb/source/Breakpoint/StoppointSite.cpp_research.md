# Research: sources/llvm-project/lldb/source/Breakpoint/StoppointSite.cpp

## Purpose
This file implements constructors for the concrete stoppoint-site base class that represents an addressable stop location in the inferior.

## Important APIs/Data Structures
`StoppointSite` stores a site ID, load address, hardware-required flag, byte size, and hit counter. Two constructors support unknown byte size and known byte size initialization.

## Control Flow
Both constructors initialize data members directly. The three-argument constructor sets byte size to zero. The four-argument constructor stores the provided byte size. Both initialize the hit counter to its default state.

## Dependencies
It includes `StoppointSite.h` and uses LLDB's `break_id_t` and `addr_t` types.

## Integration Points
`BreakpointSite` and `Watchpoint` build on this base to track address, size, hardware requirements, and hit counts. Process code and stop handling read these shared fields through the class interface declared in the header.

## Risks
The base only stores values; it does not validate address ranges, byte sizes, or hardware feasibility. A zero byte size has meaning for uninitialized or not-yet-installed sites, so downstream code must check it before range calculations.

## Test/Build Signals
This file builds into `lldbBreakpoint`. It is indirectly covered by tests for breakpoint site creation, watchpoint creation, hit-count reporting, and hardware-required behavior.
