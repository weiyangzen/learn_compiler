# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_thread_history.cpp

## Purpose
Implements formatted thread creation history output from a `ThreadRegistry`. It groups thread creation records by stack id to reduce repeated stack trace output.

## Important APIs and Data Structures
Defines `PrintThreadHistory(ThreadRegistry &registry, InternalScopedString &out)`. It uses `ThreadRegistryLock`, `InternalMmapVector<const ThreadContextBase *>`, `Sort`, `ThreadContextBase` fields such as `stack_id`, `unique_id`, `os_id`, `name`, and `parent_tid`, and `StackDepotGet`.

## Control Flow
The function locks the registry, collects every thread context through `RunCallbackForEachThreadLocked`, sorts contexts by `stack_id` and `unique_id`, and emits a line describing each thread and its creator. When the stack id changes, it prints the previous stack trace from StackDepot, and it prints the last stack after the loop.

## Dependencies
The file depends on `sanitizer_thread_history.h`, `sanitizer_stackdepot.h`, sanitizer sorting utilities, thread registry APIs, and `InternalScopedString`.

## Integration Points
Sanitizer tools can append thread history to diagnostics to explain which thread created another thread. The stack ids must have been recorded in `ThreadContextBase::stack_id` by users of `ThreadRegistry`.

## Risks
The registry lock is held while formatting and while reading StackDepot entries, so callers should avoid invoking it from contexts where long locks are unsafe. Parent lookup rejects missing parents and parents with non-earlier unique ids, which prevents misleading cycles but can print `T-1` for purged or invalid data. Stack id zero or missing depot entries may produce unhelpful stack output depending on StackDepot behavior.

## Test and Build Signals
Tests should create multiple threads sharing and not sharing creation stacks, named threads, missing parents, and reused thread contexts. Output should show grouped stack traces and stable ordering by stack id then unique id.
