# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/step_over_breakpoint/TestStepOverBreakpoint.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for step over breakpoint.
- It exposes test entry points `test_step_instruction`, `test_step_over`.
- The primary test case class is `StepOverBreakpointsTestCase` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `StepOverBreakpointsTestCase`.
- Test methods: `test_step_instruction`, `test_step_over`.
- Helper/callback methods: `setUp`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldb.eFunctionNameTypeAuto`, `lldb.eStateExited`, `lldb.eStateStopped`, `lldb.eStopReasonBreakpoint`, `lldb.eStopReasonPlanComplete`, `lldbutil.get_one_thread_stopped_at_breakpoint`, `self.assertEqual`, `self.assertGreaterEqual`, `self.assertIsNotNone`, `self.assertState`, `self.assertStopReason`, `self.assertTrue`, `self.breakpoint1`, `self.breakpoint2`, `self.breakpoint3` plus 10 more.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@skipIf(bugnumber="llvm.org/pr31972", hostoslist=["windows"])`.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.cpp`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Process/thread scheduling and stop ordering can be timing-sensitive.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_step_instruction`, `test_step_over`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
