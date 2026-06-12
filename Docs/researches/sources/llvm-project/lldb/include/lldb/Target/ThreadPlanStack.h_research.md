# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStack.h

## Purpose

`ThreadPlanStack.h` declares storage for the active, completed, and discarded thread plans associated with a thread id. It supports detaching plan stacks from `Thread` objects and later reattaching by TID.

## Important APIs and Data Structures

- `ThreadPlanStack::PlanStack` is a `std::vector<ThreadPlanSP>`.
- `ThreadPlanStack` owns `m_plans`, `m_completed_plans`, and `m_discarded_plans`, plus a `Thread *` cache and recursive mutex.
- APIs include `PushPlan()`, `PopPlan()`, `DiscardPlan()`, `DiscardPlansUpToPlan()`, `GetCurrentPlan()`, `GetCompletedPlan()`, `GetPlanByIndex()`, `WillResume()`, and `ClearThreadCache()`.
- `ThreadPlanStackMap` maps `lldb::tid_t` to `ThreadPlanStack` for a `Process`.

## Control Flow

The owning `Thread` pushes plans as user or internal stepping operations are queued. Completed plans are moved to a completed list for stop reporting and return-value retrieval; discarded plans are kept separately for cleanup and diagnostics. `ThreadPlanStackMap::Update()` prunes or adds stacks according to the current thread list.

## Dependencies

The header depends on `Thread`, `Target`, `ThreadList`, `Process`, LLDB shared pointer types, streams, `ValueObject`, expression variables, standard containers, and mutexes.

## Integration Points

It is a friend of `Thread`, which is the intended access path. `Process::DumpThreadPlans` and TID-specific dump/prune operations are implemented through `ThreadPlanStackMap`.

## Risks

Plans must not cache stale `Thread *` pointers after thread-list regeneration. The recursive mutex protects stack mutation, so callers must preserve lock ordering with thread/process locks. Incorrect completed/discarded handling can lose stop reasons or return values.

## Test/Build Signals

Build signals include all thread-plan subclasses compiling against stack APIs. Runtime signals include stable plan dumps, correct completed-plan checkpoint restore/discard, successful detach/reattach by TID, and no stale thread pointer use after thread-list updates.
