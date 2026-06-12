# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-synthtype/TestDataFormatterSynthType.py

## Purpose
This Python file is an LLDB API test for `data-formatter/data-formatter-synthtype`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 53 lines and sits beside these listed files: `Makefile, TestDataFormatterSynthType.py, main.cpp, myIntSynthProvider.py`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`
- Class `DataFormatterSynthTypeTestCase` derives from `TestBase` and defines `setUp, test_with_run_command`.
- Functions/methods observed: `setUp(self)`, `test_with_run_command(self)`, `cleanup()`
- LLDB/test APIs used include `self.runCmd`, `lldbutil.run_break_set_by_file_and_line`, `self.expect`

## Control Flow
- Test entry points are `test_with_run_command`.
- Command-driven flow includes `run`; `script from myIntSynthProvider import *`; `type synth add -l myIntSynthProvider myInt`; `type format clear`; `type summary clear`; `type filter clear`; `type synth clear`.
- Assertions are centered on `self.expect` calls for `thread list`; `frame variable x`; `frame variable y`; `frame variable z`.

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.
- References listed sibling `main.cpp` directly or by module name.
- References listed sibling `myIntSynthProvider.py` directly or by module name.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.
- Calls the test harness build path before creating a target or launching the inferior.
- Exercises LLDB `type summary`, `type synth`, `type filter`, or `type format` command integration with the formatter subsystem.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.

## Test and Build Signals
- Discovered test methods: `test_with_run_command`.
- Representative LLDB commands asserted or executed: `run`; `script from myIntSynthProvider import *`; `type synth add -l myIntSynthProvider myInt`; `type format clear`; `type summary clear`; `type filter clear`; `type synth clear`.
