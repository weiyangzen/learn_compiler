# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/move_nearest/TestMoveNearest.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for move nearest.
- It exposes test entry points `test`.
- The primary test case class is `TestMoveNearest` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.lldbtest import *`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`.
- Classes: `TestMoveNearest`.
- Test methods: `test`.
- Helper/callback methods: `setUp`.
- LLDB/SB API surface includes `lldb.eStateStopped`, `lldbutil.run_break_set_by_file_and_line`, `lldbutil.run_break_set_by_symbol`, `self.assertState`, `self.assertTrue`, `self.build`, `self.dbg`, `self.getBuildArtifact`, `self.get_process_working_directory`, `self.line1`, `self.line2`, `self.line_between`, `self.line_main`, `self.registerSharedLibrariesWithTarget`, `self.runCmd`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@skipIfTargetDoesNotSupportSharedLibraries()`.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `foo.h`, `main.cpp`.
- Command integration points include `self.runCmd("settings set target.move-to-nearest-code true")`, `self.runCmd("settings set target.move-to-nearest-code false")`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
