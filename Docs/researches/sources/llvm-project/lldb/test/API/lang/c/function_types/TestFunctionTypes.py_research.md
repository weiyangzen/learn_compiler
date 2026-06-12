# Research: sources/llvm-project/lldb/test/API/lang/c/function_types/TestFunctionTypes.py

## Purpose
This Python test file drives LLDB C language API coverage for function_types. It uses LLDB dotest infrastructure to exercise the scenario named by `sources/llvm-project/lldb/test/API/lang/c/function_types` and records debugger-facing expectations in Python assertions and command checks. The file has `87` lines and is classified here as a Python LLDB API test.

## Important APIs and Data Structures
- Test classes: `FunctionTypesTestCase`.
- Test methods/helpers: `setUp`, `test`, `test_pointers`, `runToBreakpoint`.
- Harness decorators: `expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr21765")`.
- Imports: `lldb`, `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test.lldbutil`.
- LLDB/test helper calls: `self.build`, `self.runToBreakpoint`, `self.expect`, `lldbutil.run_break_set_by_symbol`, `self.runCmd`, `self.platformIsDarwin`, `self.getBuildArtifact`, `lldbutil.run_break_set_by_file_and_line`, `lldbutil.check_breakpoint`, `expect`, `runCmd`.
- Scenario features: build=True, launch/process=True, breakpoints=True, expressions=True.

## Control Flow
Control starts in the discovered test methods (`test`, `test_pointers`). The methods configure the fixture, then move LLDB through setup, stop, query, and assertion phases; helper methods in the same class factor repeated command sequences when present.

## Dependencies
Depends on the LLDB Python test framework modules imported above, any decorators that gate platform/compiler behavior, and sibling fixture files in `sources/llvm-project/lldb/test/API/lang/c/function_types`. Embedded command strings are dependencies because prompt wording, process state, and source-line comments can affect the asserted output.

## Integration Points
Dotest discovers the class in `TestFunctionTypes.py` and runs the `test*` methods. When the test builds or launches a target, it integrates with the directory Makefile and compiled fixture; when it is IO-focused, it also integrates with pseudo-terminal, editline, or process I/O handling inside LLDB.

## Risks
Risks include platform-specific skips hiding regressions, timing-sensitive process I/O, dependence on exact LLDB diagnostic text, expression-parser differences across debug-info formats, and source-line drift breaking breakpoint selection.

## Test and Build Signals
Test/build signals are decorators, `test*` entry points, calls such as `self.build`, `self.runToBreakpoint`, `self.expect`, `lldbutil.run_break_set_by_symbol`, `self.runCmd`, `self.platformIsDarwin`, `self.getBuildArtifact`, `lldbutil.run_break_set_by_file_and_line`, `lldbutil.check_breakpoint`, `expect`, and 1 more, and visible fixture actions: build=True, launch=True, breakpoint setup=True.
