# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanSingleThreadTimeout.h

## Purpose

`ThreadPlanSingleThreadTimeout.h` declares a leaf `ThreadPlan` used to detect likely deadlock while LLDB is running one thread with other threads stopped. It starts a timer after an internal stop and, on timeout, interrupts the thread and resumes execution with all threads running.

## Important APIs and Data Structures

- `ThreadPlanSingleThreadTimeout` derives from `ThreadPlan`.
- `TimeoutInfo` stores whether a timeout plan is alive and the last timeout state.
- `PushNewWithTimeout()` creates a fresh timeout plan for a thread.
- `ResumeFromPrevState()` recreates the timeout plan from a saved `TimeoutInfo`.
- Overrides include `WillStop()`, `DidPop()`, `DoPlanExplainsStop()`, `ShouldStop()`, `GetPlanRunState()`, `MischiefManaged()`, `SetStopOthers()`, and `StopOthers()`.

## Control Flow

The plan moves through `WaitTimeout`, `AsyncInterrupt`, and `Done`. A timer thread waits for elapsed timeout from `m_timeout_start`; when it fires, `HandleTimeout()` issues an async interrupt. Event handling decides whether the stop is the timeout interrupt and whether execution should continue with all threads resumed.

## Dependencies

This header depends on `Thread`, `ThreadPlan`, LLDB event/state/log utilities, and C++ threading primitives: mutex, condition variable, thread, and steady-clock time points.

## Integration Points

`TimeoutResumeAll` wraps this class for opt-in stepping plans. The plan integrates with thread plan queues, async process interrupts, and `ThreadPlan` stop/resume state queries.

## Risks

Timer lifetime and `DidPop()` cleanup must avoid use-after-free across the plan thread and timer thread. Incorrect state restoration can repeat interrupts or skip the resume-all recovery. Stop-others behavior is intentionally overridden, so regressions can affect global process scheduling.

## Test/Build Signals

Build signals are successful inclusion with thread-plan users and no missing concurrency headers. Runtime signals include single-thread stepping that does not hang indefinitely, timeout plans being popped cleanly, and execution resuming with all threads after timeout interrupts.
