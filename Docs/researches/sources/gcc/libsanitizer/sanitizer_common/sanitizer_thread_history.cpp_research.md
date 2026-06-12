# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_thread_history.cpp

## Purpose
This file renders a compact thread-creation history from the generic `ThreadRegistry`, deduplicating repeated creation stack traces for readability.

## Important APIs/Data Structures
- `PrintThreadHistory(ThreadRegistry&, InternalScopedString&)`
- `InternalMmapVector<const ThreadContextBase *> stacks`: temporary sortable list of thread contexts.
- `StackDepotGet(...)`: resolves stored stack ids into printable stack traces.

## Control Flow
- The function acquires `ThreadRegistryLock`, collects every thread context through `RunCallbackForEachThreadLocked`, and sorts them primarily by `stack_id` and secondarily by `unique_id`.
- It uses small lambdas to format thread identity and to resolve the parent thread only when the parent still exists and has an earlier `unique_id`.
- While iterating the sorted list, it emits one line per thread describing who created it.
- Whenever the stack id changes, it prints the previous stack trace from `StackDepot`, effectively deduplicating identical creation stacks shared by multiple threads.

## Dependencies
- `sanitizer_thread_registry.h` for `ThreadRegistry` and `ThreadContextBase`.
- `sanitizer_stackdepot.h` for stack-id lookup and printing.

## Integration Points
- Useful for sanitizers that want a textual thread ancestry summary in reports or debugging output.
- Consumes `stack_id` and `parent_tid` fields populated by `ThreadRegistry`.

## Risks
- Parent relationships are intentionally conservative; if a parent context was reused or has a non-monotonic identity relationship, the code suppresses it rather than risk printing a bogus lineage.
- History quality depends entirely on upstream code capturing meaningful `stack_id` values during thread creation.

## Test/Build Signals
- The deduplication-by-stack-id behavior is the key functional property to test.
- The output format is deterministic because of explicit sorting, which is a good signal for snapshot-style tests.
