# Research: sources/llvm-project/lldb/source/Commands/CommandObjectStats.cpp

## Purpose
This file implements LLDB's `statistics` command family. It enables or disables collection and dumps metrics in JSON format.

## Important APIs/data structures
- `CommandObjectStatsEnable` and `Disable` toggle global collection through `DebuggerStats`.
- `CommandObjectStatsDump` reports metrics through `DebuggerStats::ReportStatistics`.
- `StatisticsOptions` controls summary-only output, debug-info loading, and inclusion of targets, modules, transcript, and plugins.
- `OptionArgParser::ToBoolean` parses boolean-valued dump switches.

## Control flow
`statistics enable` fails if collection is already enabled, otherwise sets collection on. `statistics disable` fails if collection was not enabled, otherwise sets it off. `statistics dump` optionally targets all debugger targets or the current target, warns when transcript output is requested but transcript saving is disabled, emits formatted JSON from `ReportStatistics`, and marks success.

The top-level `CommandObjectStats` constructor registers `enable`, `disable`, and `dump`.

## Dependencies
The implementation depends on debugger statistics APIs, command interpreter/result classes, generated statistics option tables, target access, and option parsing.

## Integration points
Statistics commands operate at the debugger metrics layer but are exposed through the command interpreter. Dumping can be scoped to the current target or all targets and can include transcript data only if command transcript saving is active.

## Risks
Collection state is global through `DebuggerStats`, so enable/disable behavior affects more than the current target. Dumping with `--all-targets` bypasses current-target scoping. `--load-all-debug-info` can make dumping expensive. Transcript output may be requested without saved transcript data, producing only a warning.

## Test/build signals
Tests should cover enabling from disabled state, duplicate enable errors, disabling from enabled state, disabling before enable errors, dumping current versus all targets, summary-only and include/exclude boolean options, transcript warning behavior, plugin/module inclusion, and JSON formatting validity.
