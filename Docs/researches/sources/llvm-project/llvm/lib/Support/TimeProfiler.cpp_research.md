# Research: sources/llvm-project/llvm/lib/Support/TimeProfiler.cpp

Source group: `group-006390-b11e4a9d7acc`
Grouped report: `Docs/researches/groups/group-006390-b11e4a9d7acc_research.md`

## `sources/llvm-project/llvm/lib/Support/TimeProfiler.cpp`
- Purpose: implements LLVM’s per-thread hierarchical time trace profiler and emits Chrome/Perfetto-compatible JSON trace events plus aggregate “Total …” pseudo-threads.
- Important symbols: `TimeTraceProfilerEntry` stores start/end/name/metadata/event kind; `InProgressEntry` keeps an open duration event plus child instant events; `TimeTraceProfiler` owns `Stack`, completed `Entries`, and `CountAndTotalPerName`; TLS `TimeTraceProfilerInstance` is the active profiler for the current thread.
- Event model: `begin()` records complete or async events, `insert()` adds instant events to the current open scope only, `end()` closes a specific or topmost event, applies microsecond granularity filtering, and updates per-name aggregate counts only for topmost active instances of the same name.
- Dependencies/configuration: uses `steady_clock` for relative trace timestamps, `system_clock` for absolute `beginningOfTime`, `llvm::json::OStream` for output, LLVM threading/process helpers for PID/TID/thread name, and a global mutex-protected `Instances.List` for finished worker-thread profilers.
- Integration role: main thread initializes and writes; worker threads call `timeTraceProfilerFinishThread()` to transfer their profiler into the global list before final write. Output includes metadata events for process/thread naming and a `beginningOfTime` field for cross-process correlation.
- Risks: lifecycle is assertion-heavy and order-sensitive; all open scopes across all threads must be ended before `write()`. Worker profilers are moved into a shared list but not removed until cleanup. Instant events are silently dropped when no parent scope exists or parent duration is below granularity.
- Study notes: async events are encoded as separate `"b"`/`"e"` entries with fixed `"id": 0`; complete events use `"X"`; instant events use `"i"`. Duration truncation is avoided by casting time points, not durations, to microseconds before subtraction.
