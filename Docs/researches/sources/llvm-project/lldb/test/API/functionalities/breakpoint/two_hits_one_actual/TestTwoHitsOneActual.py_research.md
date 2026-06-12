# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/two_hits_one_actual/TestTwoHitsOneActual.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for two hits one actual.
- It exposes test entry points `test_two_hits_one_actual`.
- The primary test case class is `TestTwoHitsOneActual` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`.
- Classes: `TestTwoHitsOneActual`.
- Test methods: `test_two_hits_one_actual`.
- Helper/callback methods: `sample_test`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldb.eStopReasonBreakpoint`, `lldb.eStopReasonNone`, `lldbutil.run_to_source_breakpoint`, `self.assertEqual`, `self.assertStopReason`, `self.assertSuccess`, `self.build`, `self.main_source_file`, `self.sample_test`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@skipIfTargetDoesNotSupportThreads()`, `@skipIf(oslist=["linux"], archs=["arm$", "aarch64"])`.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.cpp`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Process/thread scheduling and stop ordering can be timing-sensitive.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_two_hits_one_actual`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
