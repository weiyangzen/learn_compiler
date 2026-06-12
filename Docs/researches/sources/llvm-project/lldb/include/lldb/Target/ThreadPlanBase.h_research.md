# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanBase.h

## Purpose

`ThreadPlanBase.h` defines the persistent bottom-most plan on a thread's plan stack, responsible for generic stop handling such as breakpoints, signals, and exceptions when no higher-level plan owns the stop.

## Important APIs and Data Structures

- `ThreadPlanBase` derives from `ThreadPlan` and is created through `Thread::QueueBasePlan`.
- It overrides description, validation, `ShouldStop`, `ShouldReportStop`, `StopOthers`, plan run state, `WillStop`, `MischiefManaged`, `OkayToDiscard`, `IsBasePlan`, and run direction.
- Protected overrides include `DoWillResume` and `DoPlanExplainsStop`.
- The constructor is protected and copy/assignment are deleted.

## Control Flow

Every live thread stack contains a base plan. When stops are not handled by newer plans, the base plan explains generic process stops and determines whether they should be reported. It cannot be discarded, and its direction follows the process base direction so reverse/forward execution decisions have a stable fallback.

## Dependencies

The header depends on `Process.h`, `Thread.h`, and `ThreadPlan.h`, plus stop events, streams, votes, and run state types inherited from the base plan interface.

## Integration Points

`Process` is friended because it manages stopper base plans. `Thread::QueueBasePlan` is the factory path. `StopInfo` friends `ThreadPlanBase` so base-plan stop handling can inspect or adjust stop details when necessary.

## Risks

The base plan is non-discardable; bugs here affect all process control. It must not hide user-visible breakpoint/signal/exception stops incorrectly. If a process plugin provides a custom base plan, it must preserve generic behavior or delegate to the default implementation.

## Test/Build Signals

Build signals include thread construction and process base-plan management compiling. Runtime signals include every thread having a valid base plan, generic breakpoint/signal stops reporting when no higher plan handles them, `OkayToDiscard` remaining false, and base run direction matching process direction.
