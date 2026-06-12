# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_reset_upon_run/TestBreakpointResetUponRun.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for breakpoint reset upon run.
- It exposes test entry points `test_hitcount_reset_upon_run`.
- The primary test case class is `HitcountResetUponRun` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test.lldbutil import get_stopped_thread`.
- Classes: `HitcountResetUponRun`.
- Test methods: `test_hitcount_reset_upon_run`.
- Helper/callback methods: `check_stopped_at_breakpoint_and_hit_once`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldb.eStopReasonBreakpoint`, `self.BREAKPOINT_TEXT`, `self.assertEqual`, `self.assertTrue`, `self.build`, `self.check_stopped_at_breakpoint_and_hit_once`, `self.dbg`, `self.getBuildArtifact`, `self.get_process_working_directory`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.cpp`.

## Risks
- Process/thread scheduling and stop ordering can be timing-sensitive.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_hitcount_reset_upon_run`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
