# Research: sources/llvm-project/lldb/source/Target/ThreadPlanBase.cpp

## Purpose

`ThreadPlanBase.cpp` implements the permanent base plan on a thread. It represents default debugger stop behavior when no higher-level stepping or expression plan owns the stop.

## Important APIs/Data Structures

`ThreadPlanBase` derives from `ThreadPlan`, marks itself as a controlling plan, and installs a `ThreadPlanAssemblyTracer` when tracing is enabled. Its important methods are `ShouldStop`, `ShouldReportStop`, `DoPlanExplainsStop`, `DoWillResume`, `StopOthers`, `GetPlanRunState`, and `GetDirection`.

## Control Flow

The base plan generally handles stops that no other plan handles. It consults private stop info, discards higher plans on breakpoints/watchpoints that should stop synchronously, exceptions, exec, or stopping signals, and suppresses internal breakpoint reporting when the stop should auto-continue. It resets report votes before each resume and never reports itself complete.

## Dependencies

It depends on breakpoint and stoppoint types, `Process`, `RegisterContext`, `StopInfo`, logging, and streams.

## Integration Points

Each thread queues this as its bottom plan through `Thread::QueueBasePlan`. `Thread::ShouldStop` eventually asks the base plan when higher plans do not explain or complete a stop. `ThreadPlanStack` prevents popping or discarding the base plan.

## Risks

Incorrect stop-info interpretation here affects every debugger stop. Discarding plans on exceptions/signals/breakpoints must preserve controlling plans that opted out of discard. Reporting votes must distinguish internal auto-continue stops from user-visible stops.

## Test/Build Signals

Tests should exercise ordinary breakpoints, internal breakpoints, watchpoints, signals that stop or continue, exceptions, exec stops, and tracing. Build signals include successful linkage with `ThreadPlanAssemblyTracer` and stop-info APIs.
