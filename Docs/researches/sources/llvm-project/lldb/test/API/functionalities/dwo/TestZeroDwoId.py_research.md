# Research: sources/llvm-project/lldb/test/API/functionalities/dwo/TestZeroDwoId.py

## Purpose
This Python test driver validates split DWARF coverage where a skeleton object and a .dwo companion both carry a zero DWO ID. It defines 1 test method(s): `test_zero_dwo_id`.

## Important APIs/data structures
Important APIs are LLDB Python SB objects and test-suite helpers. Extracted classes/methods include `ExecTestCase`, `test_zero_dwo_id`. Decorators and category markers include none. Assertions use `self.assert*`, `self.expect`, `runCmd`, and packet-log helpers where present.

## Control Flow
Test control flows through `self.build()` or mock-server setup, target creation, launch/connect operations, and assertions on stops, packets, variables, or modules. Test methods in this file are `test_zero_dwo_id`, with helper methods used to share setup when present.

## Dependencies
Dependencies are restricted to listed fixture files in the same directory plus LLDB test modules imported by name: `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`, `os`. Mock GDB tests depend on `MockGDBServerResponder`, `GDBRemoteTestBase`, or `GDBPlatformClientTestBase` when imported.

## Integration Points
Integration point is the LLDB API test runner. The test driver builds or synthesizes artifacts, configures LLDB settings/platforms, then validates split DWARF coverage where a skeleton object and a .dwo companion both carry a zero DWO ID through SB API calls, command expectations, or mock packet logs.

## Risks
Primary risks: the fixture is small, so most risk comes from changing names or observable values that tests assert.

## test/build signals
Test signal is the LLDB API test runner executing 1 method(s) and all assertions passing. Build signal is `self.build()` or `yaml2obj` completing where used; mock GDB files also require expected packet-log entries and process states.
