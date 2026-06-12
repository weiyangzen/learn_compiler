# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-python-synth/TestDataFormatterPythonSynth.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `data-formatter-python-synth`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `PythonSynthDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `PythonSynthDataFormatterTestCase.test_with_run_command`, `PythonSynthDataFormatterTestCase.test_rdar10960550_with_run_command`, `PythonSynthDataFormatterTestCase.setUp`, `PythonSynthDataFormatterTestCase.data_formatter_commands`, `PythonSynthDataFormatterTestCase.rdar10960550_formatter_commands`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`.
- Key LLDB APIs/helpers referenced: `lldb.SBFileSpec`, `lldb.eByteOrderLittle`; `lldbutil.run_break_set_by_file_and_line`, `lldbutil.run_to_line_breakpoint`.
- Command surfaces covered: type summary add/list/delete/clear, type synthetic add/list/delete, type filter operations, type format add/clear, frame variable display checks, command script import/add checks, thread stop/list checks.
- Representative command/assertion strings: `type format clear`; `type summary clear`; `type filter clear`; `type synth clear`; `script from fooSynthProvider import *`; `type synth add -l fooSynthProvider foo`; `type synth add -l wrapfooSynthProvider wrapfoo`; `type summary add --summary-string "fake_a=${svar.fake_a}" foo`.

## Control Flow
- Test entry points are `test_with_run_command`, `test_rdar10960550_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`, `data_formatter_commands`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`); local formatter/provider Python modules.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-python-synth`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- regex formatter/completion expectations can be sensitive to type spelling changes.
- process-state completion depends on host platform process discovery and signal names.
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures; launches the target with `run`; expects successful process launch; checks breakpoint stop reason.
