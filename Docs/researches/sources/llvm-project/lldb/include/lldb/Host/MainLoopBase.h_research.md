# Research: sources/llvm-project/lldb/include/lldb/Host/MainLoopBase.h

## Purpose
Declares the common event-loop base for readable IO objects and scheduled callbacks.

## Important APIs/Data Structures
`MainLoopBase`, callback registration methods, `RegisterReadObject`, virtual `RunImpl`, `UnregisterReadObject`, `Interrupt`, `ProcessCallbacks`, `GetNextWakeupTime`, and RAII `ReadHandle`.

## Control Flow
Clients register callbacks immediately or after a delay, and register IO objects for read readiness. Platform loops call `ProcessCallbacks` and manage read handles; destroying a `ReadHandle` unregisters the object.

## Dependencies
Uses `IOObject`, `Status`, LLVM `DenseMap`, error handling, chrono, functional callbacks, mutex, queue, and optional wakeup times.

## Integration Points
Base class for POSIX/Windows main loops and used directly by transports that need to register input sources.

## Risks
Callback queues must be synchronized with loop execution. RAII unregister must not race platform polling. Interrupt must wake sleeping platform loops promptly.

## Test/Build Signals
Tests should schedule immediate/delayed callbacks, register/unregister read objects, verify RAII handle cleanup, and interrupt a running loop.
