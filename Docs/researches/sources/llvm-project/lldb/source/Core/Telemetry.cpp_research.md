# Research: sources/llvm-project/lldb/source/Core/Telemetry.cpp

## Purpose

`Telemetry.cpp` implements LLDB telemetry event serialization, session id generation, client telemetry ingestion, and global telemetry-manager selection. It provides a no-op manager when telemetry is disabled or no concrete manager is installed.

## Important APIs and Data Structures

- `LLDBBaseTelemetryInfo`, `ClientInfo`, `CommandInfo`, `DebuggerInfo`, `ExecutableModuleInfo`, and `ProcessExitInfo` serialize event-specific fields through an LLVM telemetry `Serializer`.
- `CommandInfo::g_command_id_seed` provides atomic command ids.
- `TelemetryManager` owns `LLDBConfig`, a session id, `preDispatch()`, `DispatchClientTelemetry()`, `GetInstance()`, and `SetInstance()`.
- `NoOpTelemetryManager` overrides dispatch paths with no-ops for disabled configurations.

## Control Flow

`TelemetryManager` construction creates a run-unique session id from a generated UUID plus a steady-clock timestamp. `preDispatch()` stamps LLDB telemetry entries with the session id and debugger id when available. `DispatchClientTelemetry()` checks configuration, validates that incoming structured data is a dictionary, extracts client fields and nanosecond timestamps, builds a `ClientInfo`, and dispatches it while logging malformed input.

`GetInstance()` returns the configured global manager only when build-time telemetry is enabled and an instance exists; otherwise it returns the static no-op manager. `SetInstance()` only installs a manager when build-time telemetry is enabled.

## Dependencies

The file depends on `Debugger`, `StructuredDataImpl`, `UUID`, LLDB logging, LLDB config enums, LLVM `Error`, `formatv`, random/UUID support, and `llvm::telemetry` serialization/dispatch types.

## Integration Points

Command execution, debugger lifecycle, executable module events, process exit events, and external clients can emit telemetry through the global manager. Client telemetry arrives as LLDB structured data and is normalized into LLDB telemetry entries.

## Risks

Telemetry is gated both at build time and runtime, so tests must cover no-op behavior as well as enabled behavior. `GetAsNanosec()` assumes dictionary values exist before calling `IsValid()`, so malformed dictionary internals could be risky if `GetValueForKey()` can return null. Timestamp conversions rely on steady-clock epoch consistency within the process. Sensitive client data handling depends on callers and backend policy outside this file.

## Test/Build Signals

Build signals include LLVM telemetry support and LLDB Core compilation. Runtime signals include serialized field presence, monotonic command ids, no-op manager behavior when disabled, manager replacement when enabled, client telemetry dictionary ingestion, malformed-entry logging, and dispatch error logging.
