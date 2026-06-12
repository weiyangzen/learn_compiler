# Research: sources/llvm-project/lldb/test/API/functionalities/deleted-executable/TestDeletedExecutable.py

## Purpose
This Python file is an LLDB API test for `deleted-executable`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 39 lines and sits beside these listed files: `Makefile, TestDeletedExecutable.py, main.cpp`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`, `os`
- Class `TestDeletedExecutable` derives from `TestBase` and defines `test`.
- Functions/methods observed: `test(self)`
- Decorators encode test gating or formatter registration details: `skipIfWindows`
- LLDB/test APIs used include `lldbutil.append_to_process_working_directory`, `lldbutil.wait_for_file_on_target`, `self.runCmd`

## Control Flow
- Test entry points are `test`.
- Command-driven flow includes `kill`.

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`, `os`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.
- Calls the test harness build path before creating a target or launching the inferior.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.
- Decorator-based skips or expected failures must stay aligned with platform/compiler support or the test can silently stop covering a scenario.

## Test and Build Signals
- Discovered test methods: `test`.
- Representative LLDB commands asserted or executed: `kill`.
- Harness decorators/signals: `skipIfWindows`.
