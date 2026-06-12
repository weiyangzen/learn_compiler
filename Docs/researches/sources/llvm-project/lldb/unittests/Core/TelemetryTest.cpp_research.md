# Research: sources/llvm-project/lldb/unittests/Core/TelemetryTest.cpp

## Purpose
This test verifies LLDB telemetry manager dispatch through a fake plugin and scoped dispatcher helper behavior.

## Important APIs/data structures
It defines `FakeTelemetryInfo` derived from `LLDBBaseTelemetryInfo`, `TestDestination` derived from LLVM telemetry `Destination`, and `FakePlugin` derived from `TelemetryManager`. Tests use `TelemetryManager::GetInstance`, `dispatch`, `addDestination`, and `ScopedDispatcher`.

## Control flow
The fixture installs `FakePlugin` through `SubsystemRAII`, obtains the telemetry manager, and adds a destination that copies received fake entries. `PluginTest` dispatches a fake entry and verifies the plugin `preDispatch` mutates its message before the destination receives it, and checks the plugin instance name. `ScopedDispatcherTest` creates three scoped dispatchers that set numeric fields; destruction dispatches entries and the test verifies received order and values.

## Dependencies
The file depends on LLDB telemetry/core plugin APIs, LLVM telemetry interfaces, LLVM error testing helpers, and GoogleTest.

## Integration points
It is part of `LLDBCoreTests` and protects telemetry extension points used by LLDB clients/plugins. The tests are disabled at compile time when `LLVM_ENABLE_TELEMETRY` is false via the `TELEMETRY_TEST` macro.

## Risks
The tests only run when telemetry is enabled; otherwise they compile as disabled tests. The destination stores copies only for `FakeTelemetryInfo`, so unrelated telemetry entries would be ignored.

## Test/build signals
Passing confirms telemetry dispatch calls plugin preprocessing, destinations receive entries, scoped dispatch happens on scope exit, and instance naming works.
