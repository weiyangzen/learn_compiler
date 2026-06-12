# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/decorator-formatters/TestDecoratorFormatters.py

## Purpose
This Python file is an LLDB API test for `data-formatter/decorator-formatters`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 37 lines and sits beside these listed files: `Makefile, TestDecoratorFormatters.py, broken_formatter.py, formatters.py, main.cpp`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`
- Class `TestCase` derives from `TestBase` and defines `test_summary, test_synthetic, test_failure`.
- Functions/methods observed: `test_summary(self)`, `test_synthetic(self)`, `test_failure(self)`
- LLDB/test APIs used include `self.runCmd`, `lldbutil.run_to_source_breakpoint`, `self.expect`, `lldb.SBFileSpec`

## Control Flow
- Test entry points are `test_summary`, `test_synthetic`, `test_failure`.
- Command-driven flow includes `command script import formatters.py`.
- Assertions are centered on `self.expect` calls for `v ic`; `v fc`; `command script import broken_formatter.py`.

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.
- References listed sibling `broken_formatter.py` directly or by module name.
- References listed sibling `formatters.py` directly or by module name.
- References listed sibling `main.cpp` directly or by module name.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.
- Calls the test harness build path before creating a target or launching the inferior.
- Imports a listed Python formatter/provider module into LLDB with `command script import`.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.

## Test and Build Signals
- Discovered test methods: `test_summary`, `test_synthetic`, `test_failure`.
- Representative LLDB commands asserted or executed: `command script import formatters.py`.
