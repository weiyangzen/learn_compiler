# Research: sources/llvm-project/lldb/test/API/lang/BoundsSafety/soft_trap/TestBoundsSafetyInstrumentationPlugin.py

## Purpose
This Python test file drives LLDB language coverage for BoundsSafety soft trap instrumentation. It uses LLDB dotest infrastructure to exercise the scenario named by `sources/llvm-project/lldb/test/API/lang/BoundsSafety/soft_trap` and records debugger-facing expectations in Python assertions and command checks. The file has `150` lines and is classified here as a Python LLDB API test.

## Important APIs and Data Structures
- Test classes: `BoundsSafetyTestSoftTrapPlugin`.
- Test methods/helpers: `_check_stop_reason_impl`, `check_state_soft_trap_minimal`, `check_state_soft_trap_with_str`, `test_call_minimal`, `test_call_with_str`.
- Harness decorators: `skipIfWindows`, `skipUnlessBoundsSafety`.
- Imports: `lldb`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test.decorators.*`.
- LLDB/test helper calls: `self.assertEqual`, `self._check_stop_reason_impl`, `self.build`, `self.createTestTarget`, `self.runCmd`, `self.check_state_soft_trap_minimal`, `self.check_state_soft_trap_with_str`, `assertEqual`, `runCmd`.
- Scenario features: build=True, launch/process=True, breakpoints=False, expressions=False.

## Control Flow
Control starts in the discovered test methods (`test_call_minimal`, `test_call_with_str`). The methods configure the fixture, then move LLDB through setup, stop, query, and assertion phases; helper methods in the same class factor repeated command sequences when present.

## Dependencies
Depends on the LLDB Python test framework modules imported above, any decorators that gate platform/compiler behavior, and sibling fixture files in `sources/llvm-project/lldb/test/API/lang/BoundsSafety/soft_trap`. Embedded command strings are dependencies because prompt wording, process state, and source-line comments can affect the asserted output.

## Integration Points
Dotest discovers the class in `TestBoundsSafetyInstrumentationPlugin.py` and runs the `test*` methods. When the test builds or launches a target, it integrates with the directory Makefile and compiled fixture; when it is IO-focused, it also integrates with pseudo-terminal, editline, or process I/O handling inside LLDB.

## Risks
Risks include platform-specific skips hiding regressions, timing-sensitive process I/O, dependence on exact LLDB diagnostic text, expression-parser differences across debug-info formats, and source-line drift breaking breakpoint selection.

## Test and Build Signals
Test/build signals are decorators, `test*` entry points, calls such as `self.assertEqual`, `self._check_stop_reason_impl`, `self.build`, `self.createTestTarget`, `self.runCmd`, `self.check_state_soft_trap_minimal`, `self.check_state_soft_trap_with_str`, `assertEqual`, `runCmd`, and visible fixture actions: build=True, launch=True, breakpoint setup=False.
