# Research: sources/llvm-project/lldb/source/Target/StopInfo.cpp

## Purpose
`StopInfo.cpp` implements LLDB's concrete stop-reason objects. It records why a thread stopped, decides whether the stop should become public, runs breakpoint/watchpoint/signal/process-event actions, exposes stop-reason data, and preserves return values or expression variables for completed thread plans.

## Important APIs and Data Structures
- Base `StopInfo` stores a weak thread reference, stop id, resume id, numeric value, description, lazy overrides, and extended info. It validates stop infos against the process stop id and detects whether the target has run since creation.
- `StopInfoBreakpoint` handles breakpoint-site stops, breakpoint hit data, internal/one-shot bookkeeping, async stopped locations, hit counts, conditions, preconditions, callbacks, auto-continue, and selected-frame suggestions.
- `StopInfoWatchpoint` handles watchpoint stops, condition evaluation, ignore counts, callbacks, watched-value snapshots, false hits, and a nested step-over-watchpoint thread plan plus `WatchpointSentry` re-enable logic.
- Other concrete classes cover Unix signals, async interrupts, trace, exceptions, processor trace, history boundary, completed thread plans, exec, fork, vfork, and vforkdone.
- Static factory methods such as `CreateStopReasonWithBreakpointSiteID`, `CreateStopReasonWithWatchpointID`, `CreateStopReasonWithSignal`, and `CreateStopReasonWithPlan` create the appropriate concrete subclasses.

## Control Flow
A stop info captures the process stop and resume ids at construction. `IsValid` checks the stop id; `HasTargetRunSinceMe` distinguishes real user resumes from expression-only resumes. `SkipOverTrapInstruction` reads bytes at the PC, asks platform and architecture plugins whether the bytes are a trap instruction, and advances PC past the trap when appropriate.

Breakpoint stop processing first records site and breakpoint metadata so descriptions remain useful even after deletion. Synchronous processing bumps hit counts and asks breakpoint sites whether they should stop. `PerformAction` then copies valid locations, evaluates breakpoint preconditions once per breakpoint, evaluates conditions, handles ignore count and auto-continue, invokes callbacks in async mode, removes one-shot breakpoints, detects callbacks that continued the target, and resets stop info when no location was actually hit. Internal breakpoints normally avoid user notification and selection.

Watchpoint processing may queue a private step-over instruction plan on targets that report watchpoints before the watched access executes. `PerformAction` disables the watchpoint while actions run, handles silent false-hit continuation, ignore counts, user expressions for conditions, callbacks, target continuation, modification-only reportability, and old/new value snapshot output.

Signal stop infos consult `UnixSignals` for stop/notify/suppress policy, add restarted reasons when notifying non-stopping signals, pass unsuppressed signals on resume, and skip over SIGTRAP trap instructions. Process-event stop infos call `Process::DidExec`, `DidFork`, `DidVFork`, or `DidVForkDone` once and usually stop only in expression-call edge cases.

## Dependencies
The file depends on breakpoint/watchpoint classes, stoppoint callback contexts, `Debugger`, user-expression evaluation, symbol blocks, `Process`, `Target`, `Thread`, `ThreadPlan`, `ThreadPlanStepInstruction`, `UnixSignals`, policy state, logging, streams, status/error handling, and `ValueObject`.

## Integration Points
`Thread` stores private and public stop infos and asks them for synchronous stop votes, actions, notification policy, resume behavior, descriptions, stop-reason data, selected-frame hints, return values, and expression variables. `Process` supplies stop/resume ids, breakpoint-site lists, Unix signal policy, watchpoint behavior, expression-running state, and exec/fork lifecycle hooks. Breakpoint and watchpoint callbacks can run commands or expressions through debugger and execution contexts.

## Risks
Breakpoint and watchpoint callbacks can resume the target or mutate breakpoints/watchpoints while stop processing is iterating, so the code preserves locations, tracks one-shot/internal state, and repeatedly checks `HasTargetRunSinceMe`. Running callbacks or conditions during expression evaluation risks recursion; policy checks and expression-running checks intentionally suppress many actions.

Watchpoint step-over handling is target-behavior dependent and must re-enable watchpoints on normal destruction and pre-resume paths. Signal SIGTRAP PC adjustment depends on platform opcode hints and architecture validation. StopInfo validity is tied to process stop ids; stale stop infos must not drive current UI or control flow. Changing notification/selection behavior for internal breakpoints, auto-continue, fork/vfork during expression calls, or completed-plan override paths can alter user-visible stop semantics.

## Test/Build Signals
Build coverage requires breakpoint, watchpoint, expression, thread-plan, Unix-signal, and process-event dependencies. Runtime tests should cover breakpoint conditions, failed conditions, preconditions, ignore counts, auto-continue, callback continuation, one-shot deletion, internal breakpoint notification suppression, deleted-breakpoint descriptions, watchpoint conditions/callbacks/false hits/value snapshots, watchpoint-before-access step-over plans, SIGTRAP trap skipping, Unix signal stop/notify/suppress behavior, plan-complete return values, exec/fork/vfork/vforkdone events, and stale stop-info invalidation after resume.
