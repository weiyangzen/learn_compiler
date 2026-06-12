# Research: sources/llvm-project/lldb/test/API/python_api/event/TestEvents.py

## Purpose

Test lldb Python event APIs.

## Important APIs and Data Structures

Important test structures include classes `EventAPITestCase`, `MyListeningThread`, `MyListeningThread`, `MyListeningThread`; functions `setUp`, `test_listen_for_and_print_event`, `test_wait_for_event`, `test_add_listener_to_broadcaster`, `wait_for_next_event`, `test_shadow_listener`, `run`, `run`, `run`; and SB/API calls `BreakpointCreateByName`, `BreakpointCreateBySourceRegex`, `CreateTarget`, `GetDataFlavor`, `GetID`, `GetLaunchFlags`, `GetLaunchInfo`, `GetListener`, `GetNumLocations`, `GetRestartedFromEvent`, `GetState`, `GetStateFromEvent`, `GetStopReasonDataAtIndex`, `GetStopReasonDataCount`, `GetType`, `SBBroadcaster`, and 9 more.

## Control Flow

The test builds a target, configures listeners and broadcasters, launches or continues the process, and validates event delivery, shadow listeners, auto-continue behavior, and process-state transitions.

## Dependencies

It depends on the LLDB Python module, `lldbsuite.test` harness utilities/decorators, and any adjacent source/YAML/JSON/Makefile fixtures named by the test. Decorator gates include `expectedFailureAll`, `expectedFailureNetBSD`, `expectedFlakeyLinux("llvm.org/pr23730")`, `skipIfLinux`, `skipIfNetBSD`, `skipIfWindows`.

## Integration Points

This file is discovered by the LLDB API test runner. It integrates with neighboring fixture files through `self.build()`, `getBuildArtifact()`, `SBFileSpec`, source line markers, yaml2obj outputs, or inline-test comments.

## Risks

The main risks are API contract drift, platform-specific skips getting out of sync, fragile source-marker strings, and tests accidentally depending on stale process/debugger state.

## Test and Build Signals

Passing signals are successful LLDB API test execution, valid targets or command results, expected breakpoints/events/values, and no unexpected Python exceptions. The test is explicitly structured to run without normal debug info where marked.
