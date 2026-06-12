# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TaskTimer.cpp

## Purpose
Implements lightweight timing storage for Intel PT trace tasks. It records elapsed durations per named task and exposes global or per-thread timer scopes.

## Important APIs/data structures
- `ScopedTaskTimer::ForEachTimedTask`: iterates recorded task name/duration pairs.
- `TaskTimer::ForThread(lldb::tid_t)`: returns or creates a timer scope for one thread id.
- `TaskTimer::ForGlobal()`: returns the global timer scope.

## Control flow
`ForThread` looks up a thread id in a `DenseMap` and `try_emplace`s a new `ScopedTaskTimer` if absent. `ForEachTimedTask` walks the unordered map of timed tasks and invokes the provided callback.

## Dependencies
Depends on `TaskTimer.h`, LLDB tid type, LLVM `DenseMap`, and standard chrono/function/unordered_map facilities.

## Integration points
`ThreadDecoder::DoDecode` uses `TraceIntelPT::GetThreadTimer(...).TimeTask("Decoding instructions", ...)` to time decoding. Other Intel PT reporting paths can call `ForEachTimedTask` to show timing diagnostics.

## Risks
Repeated timings with the same task name use `unordered_map::insert`, so later tasks with the same name are ignored rather than accumulated or replaced. There is no synchronization; timers are intended for single-threaded access or externally synchronized plugin workflows.

## Test/build signals
Tests can verify task callback iteration, per-thread timer identity, and global timer availability. Build coverage comes through the Intel PT plugin target.
