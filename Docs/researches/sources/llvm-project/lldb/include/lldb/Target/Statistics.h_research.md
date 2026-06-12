# Research: sources/llvm-project/lldb/include/lldb/Target/Statistics.h

## Purpose

`Statistics.h` defines LLDB's target/debugger statistics model: cheap timers, counters, module-level metrics, summary-provider invocation metrics, target-session timing, and JSON reporting options used by the `statistics` command.

## Important APIs and Data Structures

- `StatsDuration` stores accumulated microsecond durations in an atomic integer and exposes chrono-compatible `get()`, reset, and `operator+=`.
- `ElapsedTime` is the RAII timer that adds elapsed wall-clock time to a referenced `StatsDuration`.
- `StatisticsMap`, `StatsSuccessFail`, `DWOStats`, `ModuleStats`, and `ConstStringStats` hold plugin timings, success/failure counters, DWO counts, per-module symbol/debug-info metrics, and interned-string memory stats.
- `StatisticsOptions` controls report shape: summary-only, load-all-debug-info, include targets/modules/transcript/plugins.
- `SummaryStatistics` and `SummaryStatisticsCache` track type-summary provider invocation count and total time under mutex protection.
- `TargetStats` stores target lifecycle timing, expression/frame-variable counters, module identifiers, and source-map/realpath counters.
- `DebuggerStats` owns the global expensive-statistics switch and debugger-wide report/reset entry points.

## Control Flow

Callers wrap measured scopes in `ElapsedTime`, which snapshots `StatsClock::now()` at construction and updates a shared duration at destruction. Type summary formatting obtains a provider-specific `SummaryStatistics` from `SummaryStatisticsCache`, creates a `SummaryInvocation`, and increments count when the invocation object exits. Targets collect and reset `TargetStats`, then `DebuggerStats::ReportStatistics` serializes one target or all debugger targets to JSON according to `StatisticsOptions`.

## Dependencies

The header depends on LLDB data formatter types, `ConstString`, `RealpathPrefixes`, `Stream`, forward declarations for debugger/target/module objects, LLVM `StringMap`, LLVM JSON, atomics, chrono, mutexes, optionals, strings, and vectors.

## Integration Points

`Target.h` embeds `TargetStats` and exposes `ReportStatistics`, `ResetStatistics`, and `GetStatistics`. Module and type-system code feed `ModuleStats`; data formatter code feeds `SummaryStatisticsCache`; debugger commands use `DebuggerStats` to report or reset metrics.

## Risks

Statistics collection runs across debugger threads, so relaxed atomics and mutex boundaries must remain intentional. RAII timing can overcount if copied or if scopes are too broad. Defaults in `StatisticsOptions` affect command output compatibility. JSON field changes can break scripts consuming LLDB statistics.

## Test/Build Signals

Build signals include successful compilation of targets that include statistics through `Target.h`. Runtime signals include stable JSON for `statistics dump`, correct reset behavior, no races in summary-provider statistics, and expected module/debug-info counts when loading targets with separate debug info or DWO files.
