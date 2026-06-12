# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepOverBreakpoint.h

## Purpose

`ThreadPlanStepOverBreakpoint.h` declares the plan used when a thread must execute the instruction currently covered by a breakpoint site without immediately re-triggering that breakpoint.

## Important APIs and Data Structures

- `ThreadPlanStepOverBreakpoint` derives from `ThreadPlan`.
- It exposes `SetAutoContinue()`, `ShouldAutoContinue()`, `GetBreakpointLoadAddress()`, `SetDeferReenableBreakpointSite()`, `GetDeferReenableBreakpointSite()`, and `SetReenabledBreakpointSite()`.
- Overrides include stop/run decisions, breakpoint re-enable cleanup in `DidPop()` and `ThreadDestroyed()`, and `DoWillResume()`.
- State tracks breakpoint address, breakpoint-site id, auto-continue, re-enabled status, and deferred re-enable status.

## Control Flow

Before resuming, the plan disables or coordinates the breakpoint site so the thread can single-step the real instruction. When the plan completes or is destroyed, it re-enables the site unless re-enable is deferred to `ThreadList` or already recorded.

## Dependencies

The header depends on `Thread`, `ThreadPlan`, LLDB breakpoint ids, stop events, and `ThreadList` coordination implied by the deferred re-enable contract.

## Integration Points

It is used by breakpoint stop handling and can defer re-enable for multiple threads stepping over the same site. Auto-continue lets process control hide internal breakpoint-stepping stops.

## Risks

Breakpoint-site re-enable ordering is delicate: enabling too early can trap another stepping thread; enabling too late can miss user breakpoints. `ThreadDestroyed()` must clean up without toggling stale sites.

## Test/Build Signals

Signals include multi-thread stepping over the same breakpoint, no repeated breakpoint hit at the same PC, correct auto-continue behavior, and breakpoint sites restored after plan pop or thread destruction.
