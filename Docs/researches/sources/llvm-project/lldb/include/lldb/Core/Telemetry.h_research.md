# Research: sources/llvm-project/lldb/include/lldb/Core/Telemetry.h

## Purpose
Defines LLDB telemetry configuration, event kinds, event payload structures, and the singleton manager interface for dispatching telemetry entries.

## Important APIs/Data Structures
`LLDBConfig` extends LLVM telemetry config. `LLDBEntryKind` and `LLDBBaseTelemetryInfo` describe LLDB-specific event typing. Payloads include `ClientInfo`, `CommandInfo`, `DebuggerInfo`, `ExecutableModuleInfo`, and `ProcessExitInfo`. `TelemetryManager` extends `llvm::telemetry::Manager` with config, instance name, session id, singleton setters/getters, and debugger association.

## Control Flow
Telemetry producers construct typed info records and call the manager. Inline helpers check `EnableTelemetry`, then attempt dispatch while logging errors. Payload `classof` functions enable LLVM-style runtime type checks.

## Dependencies
Uses LLVM telemetry, LLDB logging, `Debugger`, `Module`, and process/debugger metadata types.

## Integration Points
Command handling, debugger lifecycle, module loading, and process exit reporting can emit telemetry through the singleton manager.

## Risks
Global singleton lifetime, disabled telemetry checks, privacy-sensitive fields, and error logging paths need careful handling.

## Test/Build Signals
Build requires LLVM telemetry headers. Tests should validate disabled no-op behavior, typed dispatch, session id stability, and error handling from manager implementations.
