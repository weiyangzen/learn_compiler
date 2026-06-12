# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanRunToAddress.h

## Purpose

`ThreadPlanRunToAddress.h` defines the plan used to continue a thread until it reaches one of a set of target addresses, usually by installing temporary breakpoints.

## Important APIs and Data Structures

- `ThreadPlanRunToAddress` derives from `ThreadPlan`.
- Constructors accept an `Address`, a raw load address, or a vector of raw load addresses plus a stop-others flag.
- Overrides include description, validation, `ShouldStop`, `StopOthers`, `SetStopOthers`, plan run state, `WillStop`, `MischiefManaged`, and protected `DoPlanExplainsStop`.
- Helpers include `SetInitialBreakpoints` and `AtOurAddress`.
- State includes `m_stop_others`, destination addresses, and temporary breakpoint IDs.

## Control Flow

When queued, the plan records target addresses and installs breakpoints as needed. During execution it runs the thread until a stop occurs; if the stop is at one of its addresses or its temporary breakpoints explain the stop, it marks itself complete and allows the stop. The stop-others flag controls whether other threads are suspended while the plan runs.

## Dependencies

The header depends on `ThreadPlan.h`, vectors, LLDB private types, `Address`, break IDs, state types, events, and status reporting.

## Integration Points

`Thread::QueueThreadPlanForRunToAddress` creates this plan. Higher-level step-through or continue-until logic can use it as a subplan. Breakpoint management in `Target`/`Process` must honor the temporary breakpoint IDs created by this plan.

## Risks

Temporary breakpoints must be cleared when the plan completes or is discarded. Raw addresses need correct load-address interpretation for the current target. Multiple destination addresses require `AtOurAddress` and breakpoint matching to avoid completing at an unrelated breakpoint.

## Test/Build Signals

Build signals include thread queueing code compiling with the plan. Runtime signals include run-to-address completing at all supported address forms, stop-others behavior matching user choice, temporary breakpoints being removed, unrelated stops not completing the plan, and invalid addresses failing validation.
