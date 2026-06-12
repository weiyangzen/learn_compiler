# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/consecutive_breakpoints/TestConsecutiveBreakpoints.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for consecutive breakpoints.
- It exposes test entry points `test_continue`, `test_single_step`, `test_single_step_thread_specific`.
- The primary test case class is `ConsecutiveBreakpointsTestCase` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `ConsecutiveBreakpointsTestCase`.
- Test methods: `test_continue`, `test_single_step`, `test_single_step_thread_specific`.
- Helper/callback methods: `prepare_test`, `finish_test`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldb.SBStream`, `lldb.eStateExited`, `lldb.eStateStopped`, `lldb.eStopReasonPlanComplete`, `lldbutil.get_one_thread_stopped_at_breakpoint`, `lldbutil.run_to_source_breakpoint`, `self.assertEqual`, `self.assertFalse`, `self.assertIn`, `self.assertIsNotNone`, `self.assertState`, `self.assertTrue`, `self.bkpt_address`, `self.breakpoint2`, `self.build` plus 5 more.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@no_debug_info_test`, `@no_debug_info_test`, `@no_debug_info_test`, `@skipIf(`.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.cpp`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Process/thread scheduling and stop ordering can be timing-sensitive.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_continue`, `test_single_step`, `test_single_step_thread_specific`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
