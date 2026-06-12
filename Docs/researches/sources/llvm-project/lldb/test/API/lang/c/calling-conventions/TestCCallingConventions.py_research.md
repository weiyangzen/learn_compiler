# Research: sources/llvm-project/lldb/test/API/lang/c/calling-conventions/TestCCallingConventions.py

## Purpose
This Python test file drives LLDB C language API coverage for calling-conventions. It uses LLDB dotest infrastructure to exercise the scenario named by `sources/llvm-project/lldb/test/API/lang/c/calling-conventions` and records debugger-facing expectations in Python assertions and command checks. The file has `93` lines and is classified here as a Python LLDB API test.

## Important APIs and Data Structures
- Test classes: `TestCase`.
- Test methods/helpers: `build_and_run`, `test_regcall`, `test_ms_abi`, `test_stdcall`, `test_vectorcall`, `test_fastcall`, `test_pascal`, `test_sysv_abi`.
- Harness decorators: `skipIf(compiler="clang", compiler_version=["<", "9.0"])`, `skipIf(compiler="clang", compiler_version=["<", "17.0"], archs=["arm64"])`, `expectedFailureAll`.
- Imports: `lldb`, `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test.lldbutil`, `lldbsuite.test_event.build_exception.BuildError`.
- LLDB/test helper calls: `self.build`, `lldbutil.run_to_source_breakpoint`, `self.build_and_run`, `self.expect_expr`, `expect_expr`.
- Scenario features: build=True, launch/process=False, breakpoints=True, expressions=True.

## Control Flow
Control starts in the discovered test methods (`test_regcall`, `test_ms_abi`, `test_stdcall`, `test_vectorcall`, `test_fastcall`, `test_pascal`, `test_sysv_abi`). The methods configure the fixture, then move LLDB through setup, stop, query, and assertion phases; helper methods in the same class factor repeated command sequences when present.

## Dependencies
Depends on the LLDB Python test framework modules imported above, any decorators that gate platform/compiler behavior, and sibling fixture files in `sources/llvm-project/lldb/test/API/lang/c/calling-conventions`. Embedded command strings are dependencies because prompt wording, process state, and source-line comments can affect the asserted output.

## Integration Points
Dotest discovers the class in `TestCCallingConventions.py` and runs the `test*` methods. When the test builds or launches a target, it integrates with the directory Makefile and compiled fixture; when it is IO-focused, it also integrates with pseudo-terminal, editline, or process I/O handling inside LLDB.

## Risks
Risks include platform-specific skips hiding regressions, timing-sensitive process I/O, dependence on exact LLDB diagnostic text, expression-parser differences across debug-info formats, and source-line drift breaking breakpoint selection.

## Test and Build Signals
Test/build signals are decorators, `test*` entry points, calls such as `self.build`, `lldbutil.run_to_source_breakpoint`, `self.build_and_run`, `self.expect_expr`, `expect_expr`, and visible fixture actions: build=True, launch=False, breakpoint setup=True.
