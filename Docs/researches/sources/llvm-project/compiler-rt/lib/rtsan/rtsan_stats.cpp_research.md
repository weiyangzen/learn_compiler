# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_stats.cpp

## Purpose
Tracks and prints RTSan error and suppression counters.

## Important APIs/Data Structures
Defines atomic counters `total_error_count`, `unique_error_count`, and `suppressed_count`; implements `IncrementTotalErrorCount`, `IncrementUniqueErrorCount`, `IncrementSuppressedCount`, and `PrintStatisticsSummary`.

## Control Flow
Increment functions perform relaxed atomic increments. Summary printing takes `ScopedErrorReportLock`, prints total and unique error counts, and prints suppression count only when a suppression file is configured.

## Dependencies
Depends on `rtsan_stats.h`, `rtsan_flags.h`, sanitizer_common atomics, report locking, and `Printf`.

## Integration Points
`rtsan.cpp` increments total/unique counters during violation handling and optionally registers summary printing at exit. `rtsan_assertions.h` increments suppressed count when function or stack suppressions match.

## Risks
Relaxed atomics are sufficient for approximate counters but provide no ordering with report text. Suppression count visibility depends on the suppressions flag spelling/API. There are no reset APIs, so unit tests in one process would share state if they inspected counts.

## Test/Build Signals
No listed test directly asserts stats output; enabling `RTSAN_OPTIONS=print_stats_on_exit=1` in functional tests is a manual/optional signal. Normal build/link validates exported stats functions.

