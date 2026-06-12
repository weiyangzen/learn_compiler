# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-smart-array/TestDataFormatterSmartArray.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `data-formatter-smart-array`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `SmartArrayDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `SmartArrayDataFormatterTestCase.test_with_run_command`, `SmartArrayDataFormatterTestCase.setUp`, `SmartArrayDataFormatterTestCase.data_formatter_commands`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`.
- Key LLDB APIs/helpers referenced: `lldb.eByteOrderLittle`; `lldbutil.run_break_set_by_file_and_line`.
- Command surfaces covered: type summary add/list/delete/clear, type format add/clear, frame variable display checks, expression display checks, thread stop/list checks.
- Representative command/assertion strings: `file`; `run`; `type format clear`; `type summary clear`; `type summary add --summary-string "${var%V}" SomeData`; `type summary add --summary-string "ptr = ${var%s}" "char *"`; `type summary add --summary-string "arr = ${var%s}" -x "char\[[0-9]+\]"`; `type summary add --summary-string "ptr = ${var%c}" "char *"`.

## Control Flow
- Test entry points are `test_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`, `data_formatter_commands`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`).

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-smart-array`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- regex formatter/completion expectations can be sensitive to type spelling changes.
- process-state completion depends on host platform process discovery and signal names.
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures; launches the target with `run`; expects successful process launch; checks breakpoint stop reason.
