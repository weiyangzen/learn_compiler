# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_on_overload/TestBreakOnOverload.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for breakpoint on overload.
- It exposes test entry points `test_break_on_overload`.
- The primary test case class is `TestBreakpointOnOverload` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import re`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `TestBreakpointOnOverload`.
- Test methods: `test_break_on_overload`.
- Helper/callback methods: `check_breakpoint`.
- LLDB/SB API surface includes `lldbutil.run_to_breakpoint_make_target`, `self.assertEqual`, `self.assertIn`, `self.assertTrue`, `self.build`, `self.check_breakpoint`, `self.target`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.

## Risks
- Assertions can become brittle if LLDB command text, stop reasons, or debug-info line tables change.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_break_on_overload`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
