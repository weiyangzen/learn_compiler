# Research: sources/llvm-project/lldb/test/API/lang/c/conflicting-symbol/TestConflictingSymbol.py

## Purpose
This Python test file drives LLDB C language API coverage for conflicting-symbol. It uses LLDB dotest infrastructure to exercise the scenario named by `sources/llvm-project/lldb/test/API/lang/c/conflicting-symbol` and records debugger-facing expectations in Python assertions and command checks. The file has `130` lines and is classified here as a Python LLDB API test.

## Important APIs and Data Structures
- Test classes: `TestConflictingSymbols`.
- Test methods/helpers: `setUp`, `test_conflicting_symbols`, `test_shadowed`.
- Harness decorators: `expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24489")`, `expectedFailureAll(bugnumber="llvm.org/pr35043")`, `skipIfWindows`.
- Imports: `lldb`, `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test.lldbutil`.
- LLDB/test helper calls: `lldbutil.mkdir_p`, `self.getBuildArtifact`, `self.build`, `self.assertTrue`, `self.registerSharedLibrariesWithTarget`, `lldbutil.run_break_set_by_source_regexp`, `self.get_process_working_directory`, `self.expect`, `lldbutil.check_breakpoint`, `self.runCmd`, `assertTrue`, `expect`, and 1 more.
- Scenario features: build=True, launch/process=True, breakpoints=True, expressions=True.

## Control Flow
Control starts in the discovered test methods (`test_conflicting_symbols`, `test_shadowed`). The methods configure the fixture, then move LLDB through setup, stop, query, and assertion phases; helper methods in the same class factor repeated command sequences when present.

## Dependencies
Depends on the LLDB Python test framework modules imported above, any decorators that gate platform/compiler behavior, and sibling fixture files in `sources/llvm-project/lldb/test/API/lang/c/conflicting-symbol`. Embedded command strings are dependencies because prompt wording, process state, and source-line comments can affect the asserted output.

## Integration Points
Dotest discovers the class in `TestConflictingSymbol.py` and runs the `test*` methods. When the test builds or launches a target, it integrates with the directory Makefile and compiled fixture; when it is IO-focused, it also integrates with pseudo-terminal, editline, or process I/O handling inside LLDB.

## Risks
Risks include platform-specific skips hiding regressions, timing-sensitive process I/O, dependence on exact LLDB diagnostic text, expression-parser differences across debug-info formats, and source-line drift breaking breakpoint selection.

## Test and Build Signals
Test/build signals are decorators, `test*` entry points, calls such as `lldbutil.mkdir_p`, `self.getBuildArtifact`, `self.build`, `self.assertTrue`, `self.registerSharedLibrariesWithTarget`, `lldbutil.run_break_set_by_source_regexp`, `self.get_process_working_directory`, `self.expect`, `lldbutil.check_breakpoint`, `self.runCmd`, and 3 more, and visible fixture actions: build=True, launch=True, breakpoint setup=True.
