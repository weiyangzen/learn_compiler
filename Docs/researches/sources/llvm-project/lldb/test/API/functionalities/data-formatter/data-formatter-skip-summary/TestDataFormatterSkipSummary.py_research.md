# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-skip-summary/TestDataFormatterSkipSummary.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `data-formatter-skip-summary`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `SkipSummaryDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `SkipSummaryDataFormatterTestCase.test_with_run_command`, `SkipSummaryDataFormatterTestCase.setUp`, `SkipSummaryDataFormatterTestCase.data_formatter_commands`.
- LLDB-facing imports: `os`, `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`.
- Key LLDB APIs/helpers referenced: `lldbutil.run_break_set_by_file_and_line`.
- Command surfaces covered: type summary add/list/delete/clear, type format add/clear, frame variable display checks, thread stop/list checks.
- Representative command/assertion strings: `file`; `run`; `type format clear`; `type summary clear`; `type summary add --summary-string "${var._M_dataplus._M_p}" std::string`; `type summary add --summary-string "Level 1" "DeepData_1"`; `type summary add --summary-string "Level 2" "DeepData_2" -e`; `type summary add --summary-string "Level 3" "DeepData_3"`.

## Control Flow
- Test entry points are `test_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`, `data_formatter_commands`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`).

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-skip-summary`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures; launches the target with `run`; expects successful process launch; checks breakpoint stop reason.
