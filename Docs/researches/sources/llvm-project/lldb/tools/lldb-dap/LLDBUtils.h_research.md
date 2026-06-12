# Research: sources/llvm-project/lldb/tools/lldb-dap/LLDBUtils.h

## Purpose
This header declares common LLDB utility functions and small RAII/helper classes used across lldb-dap request handling and session setup.

## Important APIs/Data Structures
- Command execution: `RunLLDBCommands`.
- Thread/frame helpers: `ThreadHasStopReason`, `MakeDAPFrameID`, `GetLLDBThreadIndexID`, `GetLLDBFrameID`.
- File/source helpers: `GetSBFileSpecPath`, `GetLineEntryForAddress`.
- `TelemetryDispatcher` accumulates a JSON telemetry object and dispatches it on destruction.
- `ScopeSyncMode` temporarily forces synchronous debugger operation.
- Error/settings/string helpers: `GetStopDisassemblyDisplay`, `ToError`, `GetStringValue`, `UTF16CodeunitToBytes`.

## Control Flow
The header mostly declares functions implemented in `LLDBUtils.cpp`. `TelemetryDispatcher` has inline construction/destruction flow: record start time, allow key/value setters, add end time, convert to `SBStructuredData`, and dispatch through the debugger pointer.

## Dependencies
It depends on `DAPForward.h`, protocol base strings, LLDB debugger/environment/error/file/line/target types, LLVM arrays, strings, errors, JSON, and raw streams.

## Integration Points
Execution-control handlers, stack-trace handling, launch/attach configuration, telemetry, and source/column mapping use this header. It provides the shared frame-ID contract that request handlers rely on to map DAP IDs back to LLDB frames.

## Risks
`TelemetryDispatcher` stores a raw `SBDebugger *`, so caller lifetime must exceed the dispatcher. The header includes many LLDB and LLVM types, making it a central coupling point. Inline telemetry dispatch in the destructor should not throw or depend on teardown ordering.

## Test/Build Signals
Header build signals include successful inclusion from handlers and protocol-independent utilities. Behavioral tests should exercise the implementation file plus telemetry destruction in a valid debugger context.
