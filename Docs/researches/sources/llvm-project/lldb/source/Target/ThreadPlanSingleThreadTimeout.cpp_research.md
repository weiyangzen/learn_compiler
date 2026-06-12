# Research: sources/llvm-project/lldb/source/Target/ThreadPlanSingleThreadTimeout.cpp

## Purpose

`ThreadPlanSingleThreadTimeout.cpp` implements a helper plan that prevents single-thread stop-others plans from hanging indefinitely. After a configured timeout, it sends an async interrupt and resumes other threads.

## Important APIs/Data Structures

The plan uses shared `TimeoutInfoSP` with liveness and last-state fields, an internal `State` enum (`WaitTimeout`, `AsyncInterrupt`, `Done`), a timer `std::thread`, mutex, condition variable, timeout start time, and inherited plan APIs.

## Control Flow

`PushNewWithTimeout` and `ResumeFromPrevState` only queue the timeout plan when the thread setting is nonzero, the current plan stops others, and it supports resuming others. Construction marks the info alive and starts the timer thread. The timer waits for the configured milliseconds unless popped, then calls `HandleTimeout`, sets async-interrupt state, and sends `Process::SendAsyncInterrupt`. Stop processing recognizes a stopped interrupt event in `IsTimeoutAsyncInterrupt`, clears stop-others on the current and previous plans, marks state done, and returns false so the interrupt is not reported as a user stop.

## Dependencies

The implementation depends on process events, stop info, thread settings, register/process/target infrastructure, step-out/step-through headers, logging, and C++ threading primitives.

## Integration Points

`ThreadList`/thread-plan resume logic can use this plan above a stop-others plan to recover from potential deadlocks. It delegates run state and stop-others setting to the previous plan except after timeout completion.

## Risks

Thread lifetime and join ordering are critical; `DidPop` must wake and join the timer thread. `GetRemainingTimeoutMilliSeconds` subtracts elapsed time from an unsigned value, so callers should avoid relying on it after expiration. Misidentifying async interrupts could resume other threads at the wrong time.

## Test/Build Signals

Tests should cover disabled timeout, timeout push criteria, async interrupt recognition, resumed-others behavior, no public stop reporting, timer cleanup on pop, and preserving previous state across requeue.
