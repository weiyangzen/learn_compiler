# Research: sources/llvm-project/lldb/unittests/Process/ProcessEventDataTest.cpp

## Purpose
This file tests `Process::ProcessEventData::ShouldStop` behavior using dummy process, thread, and stop-info implementations.

## Important APIs and Data Structures
The fixture initializes `FileSystem`, `HostInfo`, `PlatformMacOSX`, and `Debugger`. Local classes include `DummyProcess`, `DummyThread`, `DummyStopInfo`, and `DummyProcessEventData`. Helper functions create targets and threads with optional stop info.

## Control Flow
The active `ShouldStop` test creates a macOS target and dummy process, adds a thread with valid stop info, and checks that a stopped event should stop. It then suspends that thread and expects it to be ignored. A second scenario adds multiple threads, including one whose stop-info callback returns false and one suspended stop thread, and asserts no stop while valid stop info was found.

## Dependencies
Dependencies include LLDB process/thread/stop-info APIs, debugger and platform setup, event utilities, and GoogleTest.

## Integration Points
The test targets process event reduction logic that decides whether stopped-process events should interrupt execution.

## Risks
An older `DoOnRemoval` test is disabled with `#if 0`, leaving that behavior uncovered. The fixture uses macOS platform setup even though it is a synthetic process.

## Test/Build Signals
Passing signals suspended threads are ignored and stop-info callbacks drive `ShouldStop` and `found_valid_stopinfo` correctly.
