# Research: sources/llvm-project/lldb/include/lldb/Core/DebuggerEvents.h

## Purpose
`DebuggerEvents.h` defines event payload classes used by LLDB's debugger-facing event stream. The file covers progress notifications, diagnostic messages, and symbol-change notifications, turning internal state changes into `EventData` objects that can be dumped or converted to structured data.

## Important APIs/Data Structures
`ProgressEventData` carries a stable progress id, title, changing details, completed/total counters, and a debugger-specific flag. `DiagnosticEventData` carries severity, message text, and debugger specificity. `SymbolChangeEventData` carries a weak debugger pointer and `ModuleSpec` identifying the affected module.

Each event type exposes `GetFlavorString`, `GetFlavor`, and typed `GetEventDataFromEvent` helpers. Progress and diagnostics also expose `GetAsStructuredData`.

## Control Flow
Producers allocate an event data object and attach it to an `Event`. Consumers check the flavor, recover the typed payload, then either dump it to a `Stream` or serialize it as a `StructuredData::DictionarySP`. `SymbolChangeEventData::DoOnRemoval` is invoked when the event leaves a queue, allowing delayed symbol-change handling tied to the debugger/module.

## Dependencies
This header depends on `ModuleSpec`, `Progress`, `Event`, `StructuredData`, `Stream`, and LLDB severity/debugger pointer typedefs.

## Integration Points
`ProgressEventData` mirrors `Progress` lifecycle updates. `DiagnosticEventData` is suitable for debugger UI and API clients. `SymbolChangeEventData` integrates module identity with debugger-scoped event handling.

## Risks
Progress titles are expected to stay stable per id while details change; consumers that key on message text can mis-group events. Weak debugger ownership in symbol-change events means removal handling must tolerate expired debuggers.

## Test/Build Signals
Build failures would usually surface as missing `EventData` overrides, structured-data type mismatches, or changed `Progress::kNonDeterministicTotal` semantics. Behavioral tests should inspect flavor matching, structured payload fields, finite/non-finite progress handling, and `DoOnRemoval` side effects.
