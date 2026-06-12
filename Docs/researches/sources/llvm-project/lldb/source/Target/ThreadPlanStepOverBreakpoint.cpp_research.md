# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepOverBreakpoint.cpp

## Purpose
`ThreadPlanStepOverBreakpoint.cpp` implements the private plan LLDB uses to single-step past a breakpoint instruction at the current PC. It disables the breakpoint site, steps one instruction without resuming other threads, then reenables the site when the thread has moved away.

## Important APIs and data structures
- `ThreadPlanStepOverBreakpoint` derives from `ThreadPlan` with kind `eKindStepOverBreakpoint`.
- `m_breakpoint_addr` stores the starting PC and `m_breakpoint_site_id` identifies the breakpoint site at that address.
- `m_auto_continue` controls whether `ShouldStop()` suppresses the stop.
- `m_reenabled_breakpoint_site` and `m_defer_reenable_breakpoint_site` prevent duplicate reenable operations and support coordinated reenabling through `ThreadList`.

## Control flow
Construction captures the current PC and looks up the breakpoint site. `DoWillResume()` disables the breakpoint site before the single step. `DoPlanExplainsStop()` claims trace and none stops; it can also claim a breakpoint stop if the PC did not move, which allows another attempt. `ShouldStop()` returns the inverse of auto-continue. `WillStop()`, `DidPop()`, and `ThreadDestroyed()` all call `ReenableBreakpointSite()` to restore the breakpoint. `MischiefManaged()` completes only after the PC differs from `m_breakpoint_addr`.

## Dependencies
The file depends on `Process`, `RegisterContext`, `ThreadList`, `BreakpointSiteList`, and LLDB step logging. It uses `Process::ExecuteBreakpointSiteAction()` to disable and enable breakpoint sites rather than changing logical user breakpoints directly.

## Integration points
The plan is used by the thread-plan stack when execution is stopped on a breakpoint trap and must move past the trap safely. It reports `eStateStepping`, always stops other threads, and explicitly returns `false` from `SupportsResumeOthers()` so timeout logic does not resume all threads while the breakpoint is temporarily disabled.

## Risks
If the plan is destroyed or the thread exits while a breakpoint site is disabled, reenabling must still happen; this file covers that through multiple lifecycle hooks. Multi-threaded stepping over the same breakpoint requires the deferred reenable path to avoid enabling too early. Breakpoint stop reasons at the next instruction are intentionally not claimed, so higher-level plans must handle user-visible breakpoint hits.

## Test/build signals
Build coverage should include breakpoint-site action APIs and thread-list coordination. Runtime tests should cover stepping over a software breakpoint, concurrent threads stopped at the same breakpoint, thread destruction while stepping, and stepping onto a second breakpoint. Logs under `LLDBLog::Step` should show stop reasons and completion.
