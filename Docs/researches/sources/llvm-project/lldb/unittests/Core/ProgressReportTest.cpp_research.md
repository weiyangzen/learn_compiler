# Research: sources/llvm-project/lldb/unittests/Core/ProgressReportTest.cpp

## Purpose
This test verifies `Progress` event broadcasting for internal and external progress reports, finite and nondeterministic totals, overflow handling, throttling, and destruction completion.

## Important APIs/data structures
It uses `Progress`, `ProgressEventData`, `Debugger`, `Broadcaster`, `Listener`, `Event`, `Progress::Origin`, `Progress::kNonDeterministicTotal`, and a helper fixture that creates listeners for selected broadcast bits.

## Control flow
The fixture initializes debugger support and platform subsystems. Tests create listeners, then scope `Progress` objects so constructors, increments, and destructors emit events. They verify creation/destruction order, partial progress completion on destruction, finite overflow clamping, nondeterministic overflow suppression, minimum report-time throttling after a sleep, external progress events on the external bit, and that external progress is not received on the internal progress bit.

## Dependencies
The file depends on LLDB debugger/progress/event infrastructure, macOS platform setup, filesystem/host support, threading/sleep, and GoogleTest.

## Integration points
It is part of `LLDBCoreTests` and protects progress reporting consumed by debugger frontends and event listeners.

## Risks
The throttling test sleeps for one second and may affect test runtime. Event ordering is tied to RAII construction/destruction order. Global debugger/platform state must be initialized consistently.

## Test/build signals
Passing confirms progress events contain expected title/details/message/completed/total fields and are broadcast on the correct bits.
