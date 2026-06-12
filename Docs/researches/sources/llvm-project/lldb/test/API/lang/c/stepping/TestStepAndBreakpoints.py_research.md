# Research: sources/llvm-project/lldb/test/API/lang/c/stepping/TestStepAndBreakpoints.py

## Purpose
This Python test file drives LLDB C language API coverage for stepping. It uses LLDB dotest infrastructure to exercise the scenario named by `sources/llvm-project/lldb/test/API/lang/c/stepping` and records debugger-facing expectations in Python assertions and command checks. The file has `309` lines and is classified here as a Python LLDB API test.

## Important APIs and Data Structures
- Test classes: `TestCStepping`.
- Test methods/helpers: `setUp`, `test_and_python_api`.
- Harness decorators: `add_test_categories(["pyapi", "basic_process"])`, `expectedFailureAll(oslist=["freebsd"], bugnumber="llvm.org/pr17932")`, `expectedFailureAll(oslist=["linux"], archs=no_match(["i386", "x86_64"]))`, `expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24777")`, `expectedFailureNetBSD`.
- Imports: `lldb`, `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test.lldbutil`.
- LLDB/test helper calls: `self.build`, `self.getBuildArtifact`, `self.assertTrue`, `self.get_process_working_directory`, `lldbutil.get_threads_stopped_at_breakpoint`, `self.fail`, `self.assertGreater`, `self.assertEqual`, `self.assertStopReason`, `lldbutil.continue_to_breakpoint`, `lldbutil.get_stopped_threads`, `assertTrue`, and 3 more.
- Scenario features: build=True, launch/process=True, breakpoints=True, expressions=True.

## Control Flow
Control starts in the discovered test methods (`test_and_python_api`). The methods configure the fixture, then move LLDB through setup, stop, query, and assertion phases; helper methods in the same class factor repeated command sequences when present.

## Dependencies
Depends on the LLDB Python test framework modules imported above, any decorators that gate platform/compiler behavior, and sibling fixture files in `sources/llvm-project/lldb/test/API/lang/c/stepping`. Embedded command strings are dependencies because prompt wording, process state, and source-line comments can affect the asserted output.

## Integration Points
Dotest discovers the class in `TestStepAndBreakpoints.py` and runs the `test*` methods. When the test builds or launches a target, it integrates with the directory Makefile and compiled fixture; when it is IO-focused, it also integrates with pseudo-terminal, editline, or process I/O handling inside LLDB.

## Risks
Risks include platform-specific skips hiding regressions, timing-sensitive process I/O, dependence on exact LLDB diagnostic text, expression-parser differences across debug-info formats, and source-line drift breaking breakpoint selection.

## Test and Build Signals
Test/build signals are decorators, `test*` entry points, calls such as `self.build`, `self.getBuildArtifact`, `self.assertTrue`, `self.get_process_working_directory`, `lldbutil.get_threads_stopped_at_breakpoint`, `self.fail`, `self.assertGreater`, `self.assertEqual`, `self.assertStopReason`, `lldbutil.continue_to_breakpoint`, and 5 more, and visible fixture actions: build=True, launch=True, breakpoint setup=True.
