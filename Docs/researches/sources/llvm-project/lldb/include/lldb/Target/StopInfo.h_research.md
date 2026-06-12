# Research: sources/llvm-project/lldb/include/lldb/Target/StopInfo.h

## Purpose

`StopInfo.h` defines the polymorphic object used by LLDB threads to describe why execution stopped, whether the stop should be shown or selected, and how stop reasons interact with thread plans, process events, and operating-system thread validity.

## Important APIs and Data Structures

- `StopInfo` is `enable_shared_from_this` and stores a weak `Thread`, process stop/resume IDs, generic stop value, description text, override flags, and optional structured extended info.
- Core virtuals include `GetStopReason`, `ShouldStopSynchronous`, `ShouldNotify`, `WillResume`, `GetSuggestedStackFrameIndex`, `IsValidForOperatingSystemThread`, `WasContinueInterrupted`, stop-reason data accessors, `ShouldShow`, and `ShouldSelect`.
- Override controls include `OverrideShouldNotify`, `OverrideShouldStop`, `GetOverrideShouldStop`, and `GetOverriddenShouldStopValue`.
- Static factories create breakpoint, watchpoint, signal, interrupt, trace, thread-plan, exception, exec, processor-trace, history-boundary, fork/vfork, and vfork-done stop reasons.
- Static extraction helpers retrieve return values, expression variables, and crashing dereference values from plan-derived stop infos.

## Control Flow

Process plugins or thread-plan code create a concrete `StopInfo` and attach it to a `Thread`. When an event is removed from the process queue, privileged `Process::ProcessEventData` can call `PerformAction`; later thread-plan arbitration asks whether the stop explains execution, should stop, should notify, should select a frame, or should be hidden. Factories encode the stop reason and reason-specific payload in concrete subclasses while the base class supplies shared override and validity mechanics.

## Dependencies

The header depends on `Process.h` for process event friendships, `StructuredData` for extended payloads, public LLDB stop reason types, `Thread`, `Event`, `ValueObject`, `ExpressionVariable`, lazy booleans, and optional stack-frame indices.

## Integration Points

`Thread` owns private and public stop infos. `ThreadPlan` and `ThreadPlanBase` consult and sometimes override stop decisions. `Process::ProcessEventData` performs stop actions when process events are dequeued. User-facing thread status, selected-thread choice, expression return handling, breakpoint/watchpoint reporting, and crash diagnostics all consume `StopInfo`.

## Risks

Stop info validity is tied to process stop and resume IDs; stale stop reasons can be reported if checkpoint restoration or invalidation is wrong. Overrides can hide real breakpoints or force stops unexpectedly. `ShouldStop` must not execute inferior code; action that can run code belongs in `PerformAction`. Trap-skipping logic must be architecture-aware to avoid moving the PC incorrectly.

## Test/Build Signals

Build signals include concrete `StopInfo` subclass compilation and friend access from process/thread-plan code. Runtime signals include correct stop reasons for breakpoints, watchpoints, signals, forks, exec, exceptions, history replay boundaries, expression completion, and no stale stop info after resume or thread-state checkpoint restoration.
