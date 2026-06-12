# Research: sources/llvm-project/lldb/include/lldb/Host/posix/MainLoopPosix.h

## Purpose
Declares the POSIX main loop implementation that waits on IO handles and signals.

## Important APIs and Data Structures
`MainLoopPosix` derives from `MainLoopBase`, registers read objects and signal callbacks, runs the loop, unregisters handles, interrupts polling, and stores signal state in `SignalInfo`. `SignalHandle` provides RAII unregistration.

## Control Flow
Clients register descriptors and signals, call `Run`, and callbacks fire when descriptors become readable or signals are observed. `Interrupt` wakes the loop through an internal pipe.

## Dependencies
Depends on LLDB main-loop base, `Pipe`, host config, LLVM `DenseMap`, POSIX signals, atomics, lists, and vectors.

## Integration Points
Central to lldb-server/native process managers and any POSIX component needing event-driven fd/signal dispatch.

## Risks
Signal handling is global and concurrency-sensitive. Incorrect restoration, missed wakeups, or stale callback iterators can destabilize the process.

## Test/Build Signals
Signals include main-loop unit tests, native process event tests, signal-delivery tests, and POSIX host builds.
