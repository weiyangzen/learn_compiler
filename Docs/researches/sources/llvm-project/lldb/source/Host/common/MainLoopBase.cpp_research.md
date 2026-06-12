# Research: sources/llvm-project/lldb/source/Host/common/MainLoopBase.cpp

## Purpose
`MainLoopBase.cpp` implements timer callback scheduling shared by LLDB main-loop implementations. It lets other threads add callbacks at specific steady-clock times and asks the concrete loop to wake up when an earlier deadline appears.

## Important APIs and Data Structures
`MainLoopBase` uses a mutex-protected priority queue `m_callbacks`, where each item stores a `TimePoint` and `Callback`. Public APIs here are `AddCallback`, `ProcessCallbacks`, and `GetNextWakeupTime`.

## Control Flow
`AddCallback` locks the callback queue, determines whether the new callback is earlier than all existing callbacks, inserts it, and calls virtual `Interrupt` if the loop must wake sooner. `ProcessCallbacks` repeatedly pops and invokes all callbacks whose scheduled time is not in the future. The mutex is not held while invoking callbacks. `GetNextWakeupTime` returns the earliest scheduled point or `nullopt`.

## Dependencies
The file depends on `lldb/Host/MainLoopBase.h`, C++ mutex and chrono support, and the concrete `MainLoopBase::Interrupt` implementation supplied by platform loop subclasses.

## Integration Points
`Socket::Accept` uses main-loop callbacks to implement accept timeouts. Other event-loop users can schedule timers without knowing the platform polling mechanism.

## Risks
`AddCallback` can insert successfully but return false if interrupting the loop fails, leaving the callback queued. Callback ordering for identical time points depends on the priority queue comparator from the header. Long-running callbacks block subsequent callbacks and loop progress.

## Test/Build Signals
Tests should cover earlier vs later callback insertion, interrupt behavior, callback execution after due time, no execution before due time, callback self-scheduling, and next-wakeup reporting.
