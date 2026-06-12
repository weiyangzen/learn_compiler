# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ThreadCrashReporterTests.cpp

## Purpose
This file tests clangd's per-thread crash-handler reporting support. It verifies that handlers can be installed for a thread and invoked through the crash-reporting entry point.

## Important APIs/Data Structures
The central API is `ThreadCrashReporter`, specifically handler registration and `ThreadCrashReporter::runCrashHandlers()`. The test also uses a local `infoSignalHandler` shim and standard gtest assertions around handler side effects.

## Control Flow
The test installs crash handlers that mutate observed state, invokes the reporting path through the shim, and checks that the expected handlers ran. It then relies on object lifetime/RAII cleanup to avoid leaking handlers into later tests.

## Dependencies
It depends on clangd support code for thread crash reporting, signal-handling style invocation, and gtest. The file is narrow and does not depend on parsing or indexing.

## Integration Points
Crash reporting is support infrastructure used when clangd needs diagnostic context after failures. This test protects the thread-local handler mechanism that other components can use to attach debug state.

## Risks
Signal-safety and thread-local lifetime are the key risks. The unit test checks the basic contract but cannot fully prove behavior under real asynchronous crashes or platform-specific signal handling.

## Test/Build Signals
The signal is `ThreadCrashReporterTest.All` passing. Build failures indicate changed crash-reporter APIs; runtime failures suggest handlers are not registered, ordered, invoked, or cleaned up as expected.
