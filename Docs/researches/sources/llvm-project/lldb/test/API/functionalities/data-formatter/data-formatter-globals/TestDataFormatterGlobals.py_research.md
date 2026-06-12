# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-globals/TestDataFormatterGlobals.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `data-formatter-globals`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `GlobalsDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `GlobalsDataFormatterTestCase.setUp`, `GlobalsDataFormatterTestCase.test_with_run_command`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbutil`.
- Key LLDB APIs/helpers referenced: `lldbutil.run_break_set_by_file_and_line`.
- Command surfaces covered: type summary add/list/delete/clear, type format add/clear.
- Representative command/assertion strings: `file`; `type format clear`; `type summary clear`; `type summary add --summary-string "JustATest" Point`; `type summary add --summary-string`; `type summary add --python-script \`; `target variable g_point`; `target variable g_point_pointer`.

## Control Flow
- Test entry points are `test_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`).

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-globals`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures.
