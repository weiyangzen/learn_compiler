# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadList.h

## Purpose

`ThreadList.h` defines the process-owned thread collection with selection, update, stop/resume arbitration, expression-execution thread scoping, and breakpoint step-over coordination.

## Important APIs and Data Structures

- `ThreadList` derives from `ThreadCollection` and is friended by `Process`.
- Selection APIs include `GetSelectedThread`, `SetSelectedThreadByID`, `SetSelectedThreadByIndexID`, and selected-thread notifications.
- `ExpressionExecutionThreadPusher` is an RAII helper that pushes and pops a temporary thread ID for expression execution.
- Lookup/removal APIs find or remove threads by system ID, protocol ID, index ID, raw pointer, or vector index.
- Stop/resume arbitration includes `ShouldStop`, `ShouldReportStop`, `ShouldReportRun`, `WillResume`, `DidResume`, `DidStop`, `RefreshStateAfterStop`, and `DiscardThreadPlans`.
- Breakpoint step-over tracking maps breakpoint addresses to sets of thread IDs using `DenseMap` and `DenseSet`.

## Control Flow

The process updates its `ThreadList` after stops, then the list selects a current thread and coordinates per-thread stop decisions. Before resume, `WillResume` asks threads and plans for run direction and whether real process resume is needed. During expression evaluation, the pusher scopes a preferred execution thread. When multiple threads step over the same breakpoint address, registration and completion calls keep the breakpoint disabled until all participating threads finish.

## Dependencies

The header depends on `Thread.h`, `ThreadCollection.h`, `Iterable`, `UserID`, mutexes, vectors, process/thread IDs, votes, run directions, and LLVM dense maps/sets.

## Integration Points

`Process` owns and updates `ThreadList`. `Thread` supplies plan decisions, stop reports, and resume states. Breakpoint step-over plans call `RegisterThreadSteppingOverBreakpoint` and `ThreadFinishedSteppingOverBreakpoint`. Expression evaluation uses `ExpressionExecutionThreadPusher` when breakpoint conditions or stop hooks temporarily run on a non-selected thread.

## Risks

The precondition for assignment/update is that both lists belong to the same process. Thread selection can become stale after updates if selected IDs are not preserved. Run-direction conflicts require discarding incompatible plans. Breakpoint re-enable tracking must handle all stepping threads or breakpoints can remain disabled or be re-enabled too early.

## Test/Build Signals

Build signals include process and thread-plan code compiling against thread-list APIs. Runtime signals include correct thread selection after stop updates, expression-thread push/pop balance, stop/report vote aggregation, forward/reverse direction arbitration, proper cleanup on destroy/flush, and multi-thread breakpoint step-over re-enabling only after all registered threads finish.
