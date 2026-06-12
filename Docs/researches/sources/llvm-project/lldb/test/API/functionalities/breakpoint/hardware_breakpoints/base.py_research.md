# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/hardware_breakpoints/base.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for hardware breakpoints.
- The primary test case class is `HardwareBreakpointTestBase` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `from lldbsuite.test.lldbtest import *`.
- Classes: `HardwareBreakpointTestBase`.
- Helper/callback methods: `supports_hw_breakpoints`, `hw_breakpoints_supported`, `hw_breakpoints_unsupported`.
- LLDB/SB API surface includes `self.build`, `self.getBuildArtifact`, `self.res`, `self.runCmd`, `self.supports_hw_breakpoints`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- Command integration points include `self.runCmd("file " + self.getBuildArtifact("a.out"), CURRENT_EXECUTABLE_SET)`, `self.runCmd("breakpoint set -b main --hardware")`, `self.runCmd("run")`.

## Risks
- Assertions can become brittle if LLDB command text, stop reasons, or debug-info line tables change.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
