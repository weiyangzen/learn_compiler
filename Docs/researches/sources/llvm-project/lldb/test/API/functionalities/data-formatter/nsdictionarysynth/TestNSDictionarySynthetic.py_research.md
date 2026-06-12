# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/nsdictionarysynth/TestNSDictionarySynthetic.py

## Purpose
This Python file is an LLDB API test for `data-formatter/nsdictionarysynth`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 149 lines and sits beside these listed files: `Makefile, TestNSDictionarySynthetic.py`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`
- Class `NSDictionarySyntheticTestCase` derives from `TestBase` and defines `setUp, test_rdar11988289_with_run_command, test_rdar11988289_with_run_command_no_const, run_tests`.
- Functions/methods observed: `setUp(self)`, `test_rdar11988289_with_run_command(self)`, `test_rdar11988289_with_run_command_no_const(self)`, `run_tests(self)`, `cleanup()`
- Decorators encode test gating or formatter registration details: `skipUnlessDarwin`
- LLDB/test APIs used include `self.runCmd`, `lldbutil.run_break_set_by_file_and_line`, `self.expect`

## Control Flow
- Test entry points are `test_rdar11988289_with_run_command`, `test_rdar11988289_with_run_command_no_const`.
- Command-driven flow includes `run`; `settings set target.max-children-depth 6`; `type format clear`; `type summary clear`; `type synth clear`.
- Assertions are centered on `self.expect` calls for `thread list`; `frame variable dictionary`; `frame variable mutabledict`; `frame variable dictionary --ptr-depth 1`; `frame variable mutabledict --ptr-depth 1`; `frame variable mutabledict --ptr-depth 2`; `frame variable mutabledict --ptr-depth 3`.

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.
- Calls the test harness build path before creating a target or launching the inferior.
- Exercises LLDB `type summary`, `type synth`, `type filter`, or `type format` command integration with the formatter subsystem.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.
- Decorator-based skips or expected failures must stay aligned with platform/compiler support or the test can silently stop covering a scenario.

## Test and Build Signals
- Discovered test methods: `test_rdar11988289_with_run_command`, `test_rdar11988289_with_run_command_no_const`.
- Representative LLDB commands asserted or executed: `run`; `settings set target.max-children-depth 6`; `type format clear`; `type summary clear`; `type synth clear`.
- Harness decorators/signals: `skipUnlessDarwin`.
