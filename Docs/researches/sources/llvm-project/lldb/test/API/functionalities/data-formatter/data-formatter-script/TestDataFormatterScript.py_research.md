# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-script/TestDataFormatterScript.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `data-formatter-script`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `ScriptDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `ScriptDataFormatterTestCase.test_with_run_command`, `ScriptDataFormatterTestCase.setUp`, `ScriptDataFormatterTestCase.data_formatter_commands`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test.lldbutil`.
- Key LLDB APIs/helpers referenced: `lldbutil.run_break_set_by_file_and_line`.
- Command surfaces covered: type summary add/list/delete/clear, type format add/clear, frame variable display checks, thread stop/list checks.
- Representative command/assertion strings: `file`; `run`; `type format clear`; `type summary clear`; `n`; `type summary add --summary-string "int says ${var.integer}, and float says ${var.floating}" i_am_cool`; `type summary add i_am_cool --summary-string "Text summary"`; `type summary add i_am_cool -p --summary-string "Text summary"`.

## Control Flow
- Test entry points are `test_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`, `data_formatter_commands`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`).

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-script`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- regex formatter/completion expectations can be sensitive to type spelling changes.
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures; launches the target with `run`; expects successful process launch; checks breakpoint stop reason.
