# Research: sources/llvm-project/lldb/test/API/lang/c/shared_lib_stripped_symbols/TestSharedLibStrippedSymbols.py

## Purpose
This Python test file drives LLDB C language API coverage for shared_lib_stripped_symbols. It uses LLDB dotest infrastructure to exercise the scenario named by `sources/llvm-project/lldb/test/API/lang/c/shared_lib_stripped_symbols` and records debugger-facing expectations in Python assertions and command checks. The file has `90` lines and is classified here as a Python LLDB API test.

## Important APIs and Data Structures
- Test classes: `SharedLibStrippedTestCase`.
- Test methods/helpers: `test_expr`, `test_frame_variable`, `setUp`, `common_setup`.
- Harness decorators: `skipIfTargetDoesNotSupportSharedLibraries()`, `expectedFailureAll(oslist=["windows"])`, `skipIf(archs=["arm$"])`, `unittest.expectedFailure`.
- Imports: `unittest`, `lldb`, `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test.lldbutil`.
- LLDB/test helper calls: `self.getCompiler`, `self.getCompilerVersion`, `self.skipTest`, `self.build`, `self.common_setup`, `self.expect`, `self.getBuildArtifact`, `self.assertTrue`, `lldbutil.run_break_set_by_file_and_line`, `self.registerSharedLibrariesWithTarget`, `self.get_process_working_directory`, `lldbutil.check_breakpoint`, and 2 more.
- Scenario features: build=True, launch/process=True, breakpoints=True, expressions=True.

## Control Flow
Control starts in the discovered test methods (`test_expr`, `test_frame_variable`). The methods configure the fixture, then move LLDB through setup, stop, query, and assertion phases; helper methods in the same class factor repeated command sequences when present.

## Dependencies
Depends on the LLDB Python test framework modules imported above, any decorators that gate platform/compiler behavior, and sibling fixture files in `sources/llvm-project/lldb/test/API/lang/c/shared_lib_stripped_symbols`. Embedded command strings are dependencies because prompt wording, process state, and source-line comments can affect the asserted output.

## Integration Points
Dotest discovers the class in `TestSharedLibStrippedSymbols.py` and runs the `test*` methods. When the test builds or launches a target, it integrates with the directory Makefile and compiled fixture; when it is IO-focused, it also integrates with pseudo-terminal, editline, or process I/O handling inside LLDB.

## Risks
Risks include platform-specific skips hiding regressions, timing-sensitive process I/O, dependence on exact LLDB diagnostic text, expression-parser differences across debug-info formats, and source-line drift breaking breakpoint selection.

## Test and Build Signals
Test/build signals are decorators, `test*` entry points, calls such as `self.getCompiler`, `self.getCompilerVersion`, `self.skipTest`, `self.build`, `self.common_setup`, `self.expect`, `self.getBuildArtifact`, `self.assertTrue`, `lldbutil.run_break_set_by_file_and_line`, `self.registerSharedLibrariesWithTarget`, and 4 more, and visible fixture actions: build=True, launch=True, breakpoint setup=True.
