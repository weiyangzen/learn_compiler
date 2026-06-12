# Research: sources/llvm-project/lldb/test/API/functionalities/executable_first/TestExecutableFirst.py

## Purpose
This Python test driver validates process exec coverage that validates stop-on-exec behavior and breakpoint rebinding after the executable image changes. It defines 2 test method(s): `test_executable_is_first_before_run`, `test_executable_is_first_during_run`.

## Important APIs/data structures
Important APIs are LLDB Python SB objects and test-suite helpers. Extracted classes/methods include `TestExecutableIsFirst`, `test_executable_is_first_before_run`, `test_executable_is_first_during_run`. Decorators and category markers include `skipIfTargetDoesNotSupportSharedLibraries()`, `skipIf(oslist=no_match(lldbplatformutil.getDarwinOSTriples() + ["windows"]))`. Assertions use `self.assert*`, `self.expect`, `runCmd`, and packet-log helpers where present.

## Control Flow
Test control flows through `self.build()` or mock-server setup, target creation, launch/connect operations, and assertions on stops, packets, variables, or modules. Test methods in this file are `test_executable_is_first_before_run`, `test_executable_is_first_during_run`, with helper methods used to share setup when present.

## Dependencies
Dependencies are restricted to listed fixture files in the same directory plus LLDB test modules imported by name: `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`. Mock GDB tests depend on `MockGDBServerResponder`, `GDBRemoteTestBase`, or `GDBPlatformClientTestBase` when imported.

## Integration Points
Integration point is the LLDB API test runner. The test driver builds or synthesizes artifacts, configures LLDB settings/platforms, then validates process exec coverage that validates stop-on-exec behavior and breakpoint rebinding after the executable image changes through SB API calls, command expectations, or mock packet logs.

## Risks
Primary risks: decorators show platform- or configuration-sensitive behavior; process state, loader behavior, and platform policies can differ across operating systems.

## test/build signals
Test signal is the LLDB API test runner executing 2 method(s) and all assertions passing. Build signal is `self.build()` or `yaml2obj` completing where used; mock GDB files also require expected packet-log entries and process states.
