# Research: sources/llvm-project/lldb/include/lldb/API/SBStatisticsOptions.h

## Purpose
`SBStatisticsOptions` configures how target/debugger statistics are reported through SB APIs. It controls summary-only output and inclusion of targets, modules, transcript, and debug-info availability details.

## Important APIs/Data Structures
The API includes copy/assignment/destructor plus `SetSummaryOnly`, `GetSummaryOnly`, `SetIncludeTargets`, `GetIncludeTargets`, `SetIncludeModules`, `GetIncludeModules`, `SetIncludeTranscript`, `GetIncludeTranscript`, `SetReportAllAvailableDebugInfo`, and `GetReportAllAvailableDebugInfo`. It owns `StatisticsOptionsUP`.

## Control Flow
Clients configure options and pass them to `SBTarget::GetStatistics`. Protected `ref()` gives target internals access to private options.

## Dependencies
Includes `SBDefines.h`; uses private statistics option storage and `SBStructuredData` on the consumer side.

## Integration Points
Main integration is `SBTarget::GetStatistics(SBStatisticsOptions)` and target statistics collection/reset APIs.

## Risks
Options can significantly change output size, especially transcript/modules/debug-info reporting. Consumers must handle structured data schema changes.

## Test/Build Signals
Tests should validate option round-trips, statistics output with each inclusion flag, summary-only behavior, and compatibility when collection is disabled or reset.
