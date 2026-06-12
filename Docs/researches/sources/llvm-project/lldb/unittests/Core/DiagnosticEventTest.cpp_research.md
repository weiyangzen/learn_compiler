# Research: sources/llvm-project/lldb/unittests/Core/DiagnosticEventTest.cpp

## Purpose
Tests debugger diagnostic event broadcasting for warnings, errors, multiple debuggers, and once-only warnings.

## Important APIs/data structures
Uses `Debugger::ReportWarning`, `Debugger::ReportError`, `DiagnosticEventData`, `Broadcaster`, `Listener`, `EventSP`, and broadcast bits for warning/error.

## Control flow
The fixture initializes host, filesystem, platform, and debugger state. Tests create debugger/listener pairs, subscribe to broadcast bits, emit diagnostics, retrieve events with zero timeout, and validate prefix/message data. The multiple-debugger case emits a global error and expects every listener to receive it.

## Dependencies
Depends on debugger events, broadcaster/listener utilities, MacOSX platform setup, test subsystem helpers, and gtest.

## Integration points
Integrated into `LLDBCoreTests` and verifies the event path used to surface diagnostics to frontends.

## Risks
Zero-timeout event retrieval assumes synchronous delivery. Global diagnostic broadcasts require cleanup of all debugger instances to avoid cross-test interference.

## Test/build signals
Runtime signal is receipt and content of expected events, plus absence of repeated once-only warning events.
