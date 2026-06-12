# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_set_restart/TestBreakpointSetRestart.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for breakpoint set restart.
- It exposes test entry points `test_breakpoint_set_restart`.
- The primary test case class is `BreakpointSetRestart` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`.
- Classes: `BreakpointSetRestart`.
- Test methods: `test_breakpoint_set_restart`.
- LLDB/SB API surface includes `lldb.SBDebugger`, `lldb.SBEvent`, `lldb.SBFileSpec`, `lldb.SBProcess`, `lldb.eStateRunning`, `lldb.eStateStopped`, `self.BREAKPOINT_TEXT`, `self.assertEqual`, `self.assertTrue`, `self.build`, `self.dbg`, `self.fail`, `self.getBuildArtifact`, `self.get_process_working_directory`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@skipIfNetBSD`, `@skipIf(oslist=["freebsd"], bugnumber="github.com/llvm/llvm-project/issues/56082")`.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.cpp`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_breakpoint_set_restart`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
