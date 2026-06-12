# Research: sources/llvm-project/lldb/test/API/lang/c/global_variables/TestGlobalVariables.py

## Purpose
This Python test file drives LLDB C language API coverage for global_variables. It uses LLDB dotest infrastructure to exercise the scenario named by `sources/llvm-project/lldb/test/API/lang/c/global_variables` and records debugger-facing expectations in Python assertions and command checks. The file has `123` lines and is classified here as a Python LLDB API test.

## Important APIs and Data Structures
- Test classes: `GlobalVariablesTestCase`.
- Test methods/helpers: `setUp`, `test_without_process`, `test_c_global_variables`.
- Harness decorators: `skipIfTargetDoesNotSupportSharedLibraries()`, `skipIfDarwin`, `expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24764")`.
- Imports: `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test.lldbutil`.
- LLDB/test helper calls: `self.build`, `self.getBuildArtifact`, `self.assertTrue`, `self.expect`, `lldbutil.run_break_set_by_file_and_line`, `self.registerSharedLibrariesWithTarget`, `self.get_process_working_directory`, `lldbutil.check_breakpoint`, `self.runCmd`, `assertTrue`, `expect`, `runCmd`.
- Scenario features: build=True, launch/process=True, breakpoints=True, expressions=False.

## Control Flow
Control starts in the discovered test methods (`test_without_process`, `test_c_global_variables`). The methods configure the fixture, then move LLDB through setup, stop, query, and assertion phases; helper methods in the same class factor repeated command sequences when present.

## Dependencies
Depends on the LLDB Python test framework modules imported above, any decorators that gate platform/compiler behavior, and sibling fixture files in `sources/llvm-project/lldb/test/API/lang/c/global_variables`. Embedded command strings are dependencies because prompt wording, process state, and source-line comments can affect the asserted output.

## Integration Points
Dotest discovers the class in `TestGlobalVariables.py` and runs the `test*` methods. When the test builds or launches a target, it integrates with the directory Makefile and compiled fixture; when it is IO-focused, it also integrates with pseudo-terminal, editline, or process I/O handling inside LLDB.

## Risks
Risks include platform-specific skips hiding regressions, timing-sensitive process I/O, dependence on exact LLDB diagnostic text, expression-parser differences across debug-info formats, and source-line drift breaking breakpoint selection.

## Test and Build Signals
Test/build signals are decorators, `test*` entry points, calls such as `self.build`, `self.getBuildArtifact`, `self.assertTrue`, `self.expect`, `lldbutil.run_break_set_by_file_and_line`, `self.registerSharedLibrariesWithTarget`, `self.get_process_working_directory`, `lldbutil.check_breakpoint`, `self.runCmd`, `assertTrue`, and 2 more, and visible fixture actions: build=True, launch=True, breakpoint setup=True.
