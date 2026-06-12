# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStack.cpp

## Purpose

`ThreadPlanStack.cpp` implements storage and lifecycle management for per-thread plan stacks, plus a `ThreadPlanStackMap` keyed by thread ID for process-wide plan ownership.

## Important APIs/Data Structures

`ThreadPlanStack` maintains active `m_plans`, `m_completed_plans`, `m_discarded_plans`, completion checkpoints, and a reader/writer stack mutex. `ThreadPlanStackMap` maintains a mutex-protected map from TID to plan stack.

## Control Flow

Pushing a plan ensures the base plan invariant, inherits a tracer from the parent plan if needed, appends under lock, then calls `DidPush` outside the critical insertion scope. Popping moves the top active plan to completed plans and calls `DidPop`; discarding moves it to discarded plans. Discard helpers can remove all non-base plans, remove through a target plan, or consult controlling plans' `OkayToDiscard`. Map update adds plan stacks for new threads and optionally removes stacks for missing threads.

## Dependencies

The file depends on `Process`, `Target`, `Thread`, `ThreadPlan`, and logging support. It uses LLVM scoped reader/writer locks around stack mutation and inspection.

## Integration Points

`Thread` delegates all plan stack operations here. `ThreadList` and process plan-dump APIs use `ThreadPlanStackMap` to report and prune plans by TID. `ThreadPlanCallFunction` uses completed-plan checkpoints during thread-state checkpoint/restore.

## Risks

The base plan must never be popped or discarded. `DidPush` and `DidPop` may have side effects, including queueing more plans, so lock scope matters. Completed-plan checkpoints must be restored or discarded consistently to avoid stale return values or plan reports.

## Test/Build Signals

Tests should cover base-plan invariants, push/pop/discard ordering, private-plan filtering, completed return-value lookup, checkpoint restore/discard, destroyed-thread null-plan insertion, map updates for new/missing threads, and plan dumping.
