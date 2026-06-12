# Research: sources/llvm-project/lldb/test/API/lang/cpp/class_static/TestStaticVariables.py

## Purpose
- LLDB API test module with 4 test method(s): test_with_run_command, test_with_run_command_complete, test_with_python_FindValue, test_with_python_FindGlobalVariables.
- Defines test class structure: StaticVariableTestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `StaticVariableTestCase`.
- Test entry points: `test_with_run_command`, `test_with_run_command_complete`, `test_with_python_FindValue`, `test_with_python_FindGlobalVariables`.
- Decorators/constraints: `@expectedFailureAll(`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24764")`, `@add_test_categories(["pyapi"])`, `@skipUnlessDarwin`.
- Referenced LLDB/test objects include `Test`, `Python`, `APIs`, `StaticVariableTestCase`, `TestBase`, `Call`, `Find`, `Set`, `CURRENT_EXECUTABLE_SET`, `True`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- The test establishes source breakpoints or breakpoint names/regexes before process launch or expression evaluation.
- Execution advances to a stopped frame, then validates variables, expressions, frames, or symbols at that stop.
- Debugger commands include `"file " + self.getBuildArtifact("a.out"), CURRENT_EXECUTABLE_SET`, `"run", RUN_SUCCEEDED`.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `main.cpp`.
- Uses the public `lldb` Python API surface for debugger, target, value, type, or breakpoint operations.

## Integration Points
- Integrated by LLDB API test discovery through the `TestBase`-style Python test class and method names.
- Coordinates with the sibling Makefile/C++ fixture files to compile the inferior program used by the assertions.
- Decorator metadata controls platform/compiler/debug-info applicability in the test runner.

## Risks
- Skip/expected-failure decorators must remain aligned with compiler and platform behavior or the suite can hide real regressions.
- String-based debugger command expectations are sensitive to formatting, type printing, and expression parser changes.
- Source-line breakpoints depend on marker comments and fixture layout staying stable.

## Test and Build Signals
- Presence of 4 `test_*` method(s) is the primary discovery signal.
- Successful `self.build()` and creation of the default executable are required before debugger assertions run.
