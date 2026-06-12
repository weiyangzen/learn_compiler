# Research: sources/llvm-project/lldb/source/API/SBStatisticsOptions.cpp

## Purpose
`SBStatisticsOptions.cpp` implements public options controlling LLDB statistics reporting.

## Important APIs/data structures
`SBStatisticsOptions` owns a `StatisticsOptions` in `m_opaque_up`. APIs include copy/assignment, summary-only flag, include-targets flag, include-modules flag, include-transcript flag, report-all-available-debug-info flag, and `ref`.

## Control flow
Construction creates default `StatisticsOptions`. Each setter/getter forwards directly to the underlying object; `SetReportAllAvailableDebugInfo` maps to `SetLoadAllDebugInfo`.

## Dependencies
Dependencies include `StatisticsOptions`, `Utils::clone`, and instrumentation.

## Integration points
These options are consumed by debugger/target statistics APIs to decide detail level, target/module inclusion, transcript inclusion, and debug-info loading/reporting behavior.

## Risks
The wrapper assumes `m_opaque_up` is always present. Naming differs slightly between public "report all available debug info" and internal "load all debug info", which can confuse maintenance.

## Test/build signals
Tests should cover default values and every setter/getter round-trip. Build signals include `StatisticsOptions` flag renames or semantic changes.
