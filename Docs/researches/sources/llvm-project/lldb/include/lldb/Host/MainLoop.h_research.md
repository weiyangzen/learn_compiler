# Research: sources/llvm-project/lldb/include/lldb/Host/MainLoop.h

## Purpose
Selects the platform-specific main loop implementation type.

## Important APIs/Data Structures
`MainLoop` aliases to `MainLoopWindows` or `MainLoopPosix`.

## Control Flow
Consumers include `MainLoop.h` and get a concrete event loop for the current platform.

## Dependencies
Depends on platform main-loop implementation headers.

## Integration Points
Used by JSON transport and any host code waiting on IO objects or scheduled callbacks.

## Risks
Platform loops must satisfy the same registration, wakeup, and interrupt semantics expected by `MainLoopBase` consumers.

## Test/Build Signals
Build per platform and tests for read callbacks, timers, and interrupts through the selected `MainLoop`.
