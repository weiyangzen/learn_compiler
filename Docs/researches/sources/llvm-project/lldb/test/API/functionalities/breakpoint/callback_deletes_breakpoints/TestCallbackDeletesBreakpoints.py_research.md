# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/callback_deletes_breakpoints/TestCallbackDeletesBreakpoints.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for callback deletes breakpoints.
- It exposes test entry points `test_breakpoint_deletion_in_callback`.
- The primary test case class is `TestBreakpointDeletionInCallback` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.lldbtest import *`.
- Classes: `TestBreakpointDeletionInCallback`.
- Test methods: `test_breakpoint_deletion_in_callback`.
- Helper/callback methods: `delete_others_test`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldb.SBStringList`, `lldbutil.continue_to_breakpoint`, `lldbutil.run_break_set_by_source_regexp`, `lldbutil.run_to_source_breakpoint`, `self.assertEqual`, `self.assertFalse`, `self.assertIn`, `self.assertTrue`, `self.build`, `self.delete_others_test`, `self.main_source_file`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.c`.

## Risks
- Process/thread scheduling and stop ordering can be timing-sensitive.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_breakpoint_deletion_in_callback`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
