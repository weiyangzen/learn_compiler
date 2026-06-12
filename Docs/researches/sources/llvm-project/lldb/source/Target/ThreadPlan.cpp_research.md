# Research: sources/llvm-project/lldb/source/Target/ThreadPlan.cpp

## Purpose

`ThreadPlan.cpp` implements the abstract base behavior shared by all thread plans plus `ThreadPlanNull`, a safe placeholder for destroyed or history threads.

## Important APIs/Data Structures

`ThreadPlan` stores process/thread identity, stop/run report votes, kind/name, plan completion state, controlling/private/discard flags, cached `PlanExplainsStop` state, tracer pointer, and plan success. Core APIs include `PlanExplainsStop`, `ShouldReportStop`, `ShouldReportRun`, `WillResume`, `SetPlanComplete`, `MischiefManaged`, `RunState`, and `GetPreviousPlan`.

## Control Flow

`PlanExplainsStop` caches the result of virtual `DoPlanExplainsStop` until `WillResume` resets the cache. Report votes defer to the previous plan when the current plan has no opinion. `WillResume` logs current registers for the top plan, delegates to `DoWillResume`, and clears the cached thread pointer so a future stop can resolve a fresh `Thread`.

## Dependencies

The file depends on `Process`, `Target`, `Thread`, `RegisterContext`, debugger logging, state utilities, and atomic support for monotonically increasing plan IDs.

## Integration Points

All concrete plan files in this work item derive from `ThreadPlan` and implement plan-specific stop explanation, completion, and run-state behavior. `ThreadPlanStack` calls `DidPush`, `DidPop`, `WillResume`, and previous-plan lookup. `Thread` uses plan votes and completion state to control user-visible stops.

## Risks

Thread pointer caching is intentionally short-lived; keeping it over resumes could target a stale `Thread`. Vote deferral can propagate unexpected behavior from lower plans. Completion and success are protected by a recursive mutex, but derived classes must consistently call `SetPlanComplete` or `MischiefManaged`.

## Test/Build Signals

Build signals are virtual interface compatibility with all concrete plans. Behavioral tests should verify vote inheritance, cached stop explanation reset on resume, plan success propagation, destroyed-thread null-plan diagnostics, and tracer-forced stepping run state.
