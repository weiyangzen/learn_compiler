# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/inlined_breakpoints/TestInlinedBreakpoints.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for inlined breakpoints.
- It exposes test entry points `test_with_run_command`.
- The primary test case class is `InlinedBreakpointsTestCase` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.lldbtest import *`, `import lldbsuite.test.lldbutil as lldbutil`.
- Classes: `InlinedBreakpointsTestCase`.
- Test methods: `test_with_run_command`.
- Helper/callback methods: `setUp`, `inlined_breakpoints`.
- LLDB/SB API surface includes `lldbutil.run_break_set_by_file_and_line`, `self.addTearDownHook`, `self.build`, `self.expect`, `self.getBuildArtifact`, `self.inlined_breakpoints`, `self.line`, `self.runCmd`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `basic_type.cpp`.
- Command integration points include `self.runCmd("file " + exe, CURRENT_EXECUTABLE_SET)`, `self.runCmd("settings set target.inline-breakpoint-strategy headers")`, `self.runCmd("settings set target.inline-breakpoint-strategy always")`, `lambda: self.runCmd("settings set target.inline-breakpoint-strategy always")`, `self.runCmd("run", RUN_SUCCEEDED)`.

## Risks
- Process/thread scheduling and stop ordering can be timing-sensitive.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_with_run_command`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
