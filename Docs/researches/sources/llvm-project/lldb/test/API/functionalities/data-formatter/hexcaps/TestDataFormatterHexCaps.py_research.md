# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/hexcaps/TestDataFormatterHexCaps.py

## Purpose
This Python file is an LLDB API test for `data-formatter/hexcaps`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 87 lines and sits beside these listed files: `Makefile, TestDataFormatterHexCaps.py, main.cpp`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test.lldbtest import *`, `lldb`, `lldbsuite.test.lldbutil`
- Class `DataFormatterHexCapsTestCase` derives from `TestBase` and defines `setUp, test_with_run_command`.
- Functions/methods observed: `setUp(self)`, `test_with_run_command(self)`, `cleanup()`
- LLDB/test APIs used include `self.runCmd`, `lldbutil.run_break_set_by_file_and_line`, `self.expect`

## Control Flow
- Test entry points are `test_with_run_command`.
- Command-driven flow includes `run`; `type format add -f uppercase int`; `type format add -f hex int`; `type format delete int`; `type summary add -s "${var.first%X} and ${var.second%x}" foo`; `type summary add -s "${var.first%X} and ${var.second%X}" foo`; `next`; `type summary add -s "${var.first%x} and ${var.second%X}" foo`; `type summary add -s "${var.first%x} and ${var.second%x}" foo`; `type format delete hex`; `type summary clear`.
- Assertions are centered on `self.expect` calls for `thread list`; `frame variable mine`.

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test.lldbtest import *`, `lldb`, `lldbsuite.test.lldbutil`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.
- References listed sibling `main.cpp` directly or by module name.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.
- Calls the test harness build path before creating a target or launching the inferior.
- Exercises LLDB `type summary`, `type synth`, `type filter`, or `type format` command integration with the formatter subsystem.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.

## Test and Build Signals
- Discovered test methods: `test_with_run_command`.
- Representative LLDB commands asserted or executed: `run`; `type format add -f uppercase int`; `type format add -f hex int`; `type format delete int`; `type summary add -s "${var.first%X} and ${var.second%x}" foo`; `type summary add -s "${var.first%X} and ${var.second%X}" foo`; `next`; `type summary add -s "${var.first%x} and ${var.second%X}" foo`; `type summary add -s "${var.first%x} and ${var.second%x}" foo`; `type format delete hex`; ....
