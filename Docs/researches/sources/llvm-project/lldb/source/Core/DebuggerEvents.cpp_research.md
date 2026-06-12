# Research: sources/llvm-project/lldb/source/Core/DebuggerEvents.cpp

## Purpose
`DebuggerEvents.cpp` implements event-data payload classes for debugger progress, diagnostics, and symbol changes. These payloads are broadcast by `Debugger` and later decoded by debugger event handlers, structured-data consumers, and symbol-load notification paths.

## Important APIs/Data Structures
- `GetEventDataFromEventImpl<T>` verifies an event has data and that its flavor string matches the requested payload type.
- `ProgressEventData` exposes flavor, dumping, typed extraction, and structured dictionary conversion with title, details, message, progress id, completed, total, and debugger-specific fields.
- `DiagnosticEventData` maps severity to prefixes, dumps colored diagnostics, exposes flavor/extraction, and returns structured dictionaries with message/type/debugger-specific fields.
- `SymbolChangeEventData` exposes flavor/extraction and implements `DoOnRemoval` to apply symbol-file updates to debugger targets.

## Control Flow
Payload extraction is defensive: null event, missing data, or mismatched flavor returns null. Progress dump labels events as start, update, or end based on completed/total values and suppresses progress counts for nondeterministic totals. Diagnostic dump chooses warning or error highlighting, writes a prefix and message, and flushes. Symbol-change removal locks the weak debugger, searches each target for a module by UUID, sets the symbol file spec if missing, and calls `SymbolsDidLoad` with a one-module list.

## Dependencies
The file depends on `Debugger`, `Module`, `Progress`, `StructuredData`, stream support, LLDB event data, and LLVM `WithColor` for diagnostic highlighting.

## Integration Points
`Debugger::ReportProgress`, `Debugger::ReportDiagnosticImpl`, and `Debugger::ReportSymbolChange` produce these event payloads. `Debugger::DefaultEventHandler`, `HandleProgressEvent`, and `HandleDiagnosticEvent` consume them. Symbol locator/download workflows use `SymbolChangeEventData` to notify targets after symbol files become available.

## Risks
Flavor strings are manual runtime type tags; changing them breaks extraction. `DiagnosticEventData::Dump` uses error coloring for both info and error except warning, so presentation changes should be deliberate. `SymbolChangeEventData::DoOnRemoval` mutates modules during event cleanup and takes module recursive mutexes; ordering with other module operations needs care. Structured-data schemas are implicit and should remain stable for clients.

## Test/Build Signals
Tests should cover flavor mismatch handling, structured-data keys and values, progress start/update/end dump text, diagnostic severity prefixes, and symbol-change notification causing `SymbolsDidLoad` for matching module UUIDs. Build signals include compatibility with event, structured-data, module, and color APIs.
