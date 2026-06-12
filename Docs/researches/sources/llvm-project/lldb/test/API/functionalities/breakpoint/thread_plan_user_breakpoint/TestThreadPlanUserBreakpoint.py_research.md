# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/thread_plan_user_breakpoint/TestThreadPlanUserBreakpoint.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for thread plan user breakpoint.
- It exposes test entry points `test_thread_plan_user_breakpoint_conditional_active`, `test_thread_plan_user_breakpoint_conditional_inactive`, `test_thread_plan_user_breakpoint_unconditional_active`, `test_thread_plan_user_breakpoint_unconditional_inactive`, `test_thread_plan_user_breakpoint_callback_active`, `test_thread_plan_user_breakpoint_callback_inactive`.
- The primary test case class is `ThreadPlanUserBreakpointsTestCase` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import unittest`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `ThreadPlanUserBreakpointsTestCase`.
- Test methods: `test_thread_plan_user_breakpoint_conditional_active`, `test_thread_plan_user_breakpoint_conditional_inactive`, `test_thread_plan_user_breakpoint_unconditional_active`, `test_thread_plan_user_breakpoint_unconditional_inactive`, `test_thread_plan_user_breakpoint_callback_active`, `test_thread_plan_user_breakpoint_callback_inactive`.
- Helper/callback methods: `setUp`, `check_correct_stop_reason`, `change_breakpoints`, `check_thread_plan_user_breakpoint`, `set_up_breakpoints_condition`, `set_up_breakpoints_enable`, `set_up_breakpoints_callback`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldb.eStateExited`, `lldb.eStateStopped`, `lldb.eStopReasonPlanComplete`, `lldbutil.get_one_thread_stopped_at_breakpoint`, `lldbutil.run_to_source_breakpoint`, `self.assertEqual`, `self.assertState`, `self.assertTrue`, `self.breakpoints`, `self.build`, `self.change_breakpoints`, `self.check_correct_stop_reason`, `self.check_thread_plan_user_breakpoint`, `self.process`, `self.set_up_breakpoints_callback` plus 4 more.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.cpp`.

## Risks
- Process/thread scheduling and stop ordering can be timing-sensitive.
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_thread_plan_user_breakpoint_conditional_active`, `test_thread_plan_user_breakpoint_conditional_inactive`, `test_thread_plan_user_breakpoint_unconditional_active`, `test_thread_plan_user_breakpoint_unconditional_inactive`, `test_thread_plan_user_breakpoint_callback_active`, `test_thread_plan_user_breakpoint_callback_inactive`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
