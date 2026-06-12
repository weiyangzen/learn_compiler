# Research: sources/llvm-project/lldb/source/Core/Progress.cpp

## Purpose
`Progress.cpp` implements LLDB's `Progress` RAII reporter. A `Progress` object announces the start, throttled increments, and completion of a debugger activity, and it also emits LLVM signpost intervals when supported.

## Important APIs/Data Structures
- `Progress::g_id` is a process-wide atomic counter used to assign unique progress IDs.
- `g_progress_signposts` is a `llvm::ManagedStatic<llvm::SignpostEmitter>` used for interval instrumentation.
- The constructor accepts title, details, optional total, optional debugger, minimum report interval, and origin. It initializes totals, debugger ID, origin, timing, and details, reports initial progress, and starts a signpost interval.
- The destructor ends the signpost interval, marks completion equal to total, and reports completion.
- `Progress::Increment` atomically adds completed work, optionally updates details, enforces minimum report time with `m_last_report_time_ns`, and reports progress under `m_mutex`.
- `Progress::ReportProgress` clamps completed work to total, prevents duplicate completion reports, handles overflow regressions, selects internal/external broadcast category bits, and calls `Debugger::ReportProgress`.

## Control Flow
Construction stores the initial state, locks the progress mutex, reports a zero/initial event, and starts the signpost interval immediately before work begins. Each `Increment` ignores zero amounts, updates `m_completed`, then optionally returns early if the minimum reporting interval has not elapsed. When enough time has passed, it wins a compare-exchange on the last-report timestamp, locks, updates details if requested, and reports.

`ReportProgress` suppresses events after completion has already been reported. It reads the atomic completed count, clamps it to the total, ignores counter-overflow regressions, broadcasts through `Debugger::ReportProgress`, and records the last reported count. Destruction forces `m_completed` to `m_total` and emits the final completion event.

## Dependencies
The file depends on `lldb/Core/Progress.h`, `Debugger`, `StreamString`, LLVM signposts, atomics, chrono, mutexes, optionals, and LLDB broadcast bit constants. It uses `Timeout<std::nano>` and `Progress::Origin` from the class interface.

## Integration Points
Any long-running LLDB operation can instantiate `Progress` to publish progress to debugger listeners. `Module.cpp` uses it while registering an Xcode SDK. `Debugger::ReportProgress` is the central event/broadcast integration point, and the origin selects between internal progress and external progress broadcast categories. LLVM signposts integrate with platform profiling tools.

## Risks
- The constructor reports while holding `m_mutex`; code in report callbacks must avoid lock cycles involving the same progress object.
- Throttling is time-based and uses relaxed atomics, so exact report cadence is best-effort.
- Counter overflow is only detected as a regression relative to `m_prev_completed` and then ignored.
- The destructor always reports completion, so destroying an object early marks the activity complete from listeners' perspective.
- `m_total` uses a nondeterministic sentinel when no total is supplied, so consumers must interpret that value consistently.

## Test/Build Signals
Build signals validate `Debugger::ReportProgress`, broadcast bit constants, and LLVM signpost availability. Tests should cover initial and final reports, increment coalescing under `minimum_report_time`, detail updates, external versus internal broadcast bits, clamping completed counts to total, zero increments, overflow/regression suppression, and destructor completion behavior.
