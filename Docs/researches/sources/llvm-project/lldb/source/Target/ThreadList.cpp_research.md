# Research: sources/llvm-project/lldb/source/Target/ThreadList.cpp

## Purpose

`ThreadList.cpp` implements process-owned thread collection behavior: updating, lookup/removal, stop arbitration, run/stop event reporting, resume negotiation, selected thread management, expression execution thread tracking, and coordinated breakpoint step-over batching.

## Important APIs/Data Structures

Key state includes the inherited `m_threads`, `m_process`, `m_stop_id`, `m_selected_tid`, `m_expression_tid_stack`, and `m_threads_stepping_over_bp`. Important methods include `ShouldStop`, `ShouldReportStop`, `ShouldReportRun`, `WillResume`, `DidResume`, `DidStop`, `Update`, and breakpoint-step tracking helpers.

## Control Flow

Stop processing copies relevant threads while holding the mutex, then releases the lock before calling expensive per-thread `ShouldStop`. It precomputes stop info for all candidate threads, aggregates forced-private-run requests, and stops if any thread says to stop or if no thread has a reason on early/ambiguous stops. Resume processing chooses either a stop-others thread, a batch of threads stepping over the same breakpoint, or all runnable threads, then calls each thread's `ShouldResume` with an appropriate run state.

## Dependencies

The implementation depends on `Process`, `Thread`, `ThreadPlan`, `ThreadPlanStepOverBreakpoint`, register contexts, LLDB logging/state utilities, and LLVM dense containers.

## Integration Points

`Process` supplies the shared thread mutex, updates the list, reports base run direction, manages new-thread notifications, and enables breakpoint sites. `Thread` supplies plan state, stop/report votes, and selected-frame defaults. The expression execution pusher temporarily overrides which thread expression evaluation should use.

## Risks

Calling thread stop logic without holding the list lock avoids deadlock but means newly created threads can be missed for that stop. Stop-vote aggregation is subtle: private work before public stop overrides normal reporting. Batched breakpoint stepping must re-enable breakpoint sites only after all registered threads finish, or breakpoints can be missed or re-hit incorrectly.

## Test/Build Signals

Build signals include successful compilation with `ThreadPlanStepOverBreakpoint` and LLVM dense containers. Behavioral signals should cover multi-thread stops, suspended threads, selected-thread fallback, expression-thread stack push/pop, always-run thread names, run direction pruning, and multiple threads stepping over the same breakpoint site.
