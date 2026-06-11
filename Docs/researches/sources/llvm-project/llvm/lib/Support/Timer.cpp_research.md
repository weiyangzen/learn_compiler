# Research: sources/llvm-project/llvm/lib/Support/Timer.cpp

Source group: `group-006390-b11e4a9d7acc`
Grouped report: `Docs/researches/groups/group-006390-b11e4a9d7acc_research.md`

## `sources/llvm-project/llvm/lib/Support/Timer.cpp`
- Purpose: implements classic interval timers and timer groups for `-time-passes`/stats-style reporting, including human-readable tables, JSON key/value export, optional memory tracking, and optional Xcode signposts.
- Important symbols: `Timer` tracks `StartTime`, accumulated `Time`, `Running`, `Triggered`, and owning `TimerGroup`; `TimeRecord` snapshots wall/user/system time, malloc usage, and optionally retired instructions; `TimerGroup` owns timers, queues printable records, and manages global registration; `NamedRegionTimer` lazily maps `(group,name)` to shared timers via `Name2PairMap`.
- Global configuration: `TimerGlobals` centralizes command-line options `info-output-file`, `track-memory`, and `sort-timers`, plus `TimerLock`, default group, signpost emitter, and lazily initialized named-group map. `ManagedStatic<TimerGlobals>` fixes earlier lifetime-order bugs between independent globals.
- Dependencies: LLVM command-line, filesystem/raw streams, `sys::Process::GetTimeUsage`, `sys::Process::GetMallocUsage`, `Statistic`, mutex/signpost support, and optional macOS `proc_pid_rusage` for instruction counts.
- Integration role: timers attach to groups on `init()`, detach on destruction, and groups can print all accumulated timing either on demand or automatically on exit (`PrintOnExit`). `CreateInfoOutputFile()` reopens the configured sink each time in append mode.
- Risks: locking is subtle; some methods grab `timerLock()` and then call helpers that may also touch timer state. Timers/groups rely on destructor-time flushing, so shutdown order still matters enough to require `isTimerGlobalsConstructed()` checks. Printing order is reverse of queued insertion unless sorted.
- Study notes: `TimeRecord::getCurrentTime(true/false)` intentionally samples memory/instructions before or after `GetTimeUsage` depending on start/stop path. `printAllJSONValues()` emits flattened keys like `time.<group>.<timer>.wall`, not nested JSON objects.
