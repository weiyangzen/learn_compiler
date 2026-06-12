# Research: sources/llvm-project/lldb/include/lldb/Host/windows/MainLoopWindows.h

## Purpose
Declares the Windows main-loop implementation based on waitable events.

## Important APIs and Data Structures
`MainLoopWindows` derives from `MainLoopBase`, defines `IOEvent` and `FdInfo`, registers read objects, runs polling, unregisters handles, interrupts the loop, and exposes `Poll` returning the ready index.

## Control Flow
Clients register waitable IO handles, the loop builds a handle set, `Poll` waits for readiness or interruption, and callbacks run through the base main-loop machinery.

## Dependencies
Depends on `MainLoopBase`, Windows handle/event APIs, LLVM expected values, and containers.

## Integration Points
Used by Windows native process management, connections, and host services needing event-driven waits.

## Risks
Windows wait APIs have handle-count limits and strict lifetime rules. Stale event handles or missed disarming can cause hangs.

## Test/Build Signals
Signals include Windows main-loop tests, native process event tests, and Windows host builds.
