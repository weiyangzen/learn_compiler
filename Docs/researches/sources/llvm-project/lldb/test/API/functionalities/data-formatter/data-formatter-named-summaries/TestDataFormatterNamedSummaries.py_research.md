# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-named-summaries/TestDataFormatterNamedSummaries.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `data-formatter-named-summaries`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `NamedSummariesDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `NamedSummariesDataFormatterTestCase.setUp`, `NamedSummariesDataFormatterTestCase.test_with_run_command`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test.lldbutil`.
- Key LLDB APIs/helpers referenced: `lldbutil.run_break_set_by_file_and_line`.
- Command surfaces covered: type summary add/list/delete/clear, type format add/clear, frame variable display checks, thread stop/list checks.
- Representative command/assertion strings: `file`; `run`; `type format clear`; `type summary clear`; `type summary add --summary-string "AllUseIt: x=${var.x} {y=${var.y}} {z=${var.z}}" --name AllUseIt`; `type summary add --summary-string "First: x=${var.x} y=${var.y} dummy=${var.dummy}" First`; `type summary add --summary-string "Second: x=${var.x} y=${var.y%hex}" Second`; `type summary add --summary-string "Third: x=${var.x} z=${var.z}" Third`.

## Control Flow
- Test entry points are `test_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`).

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-named-summaries`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures; launches the target with `run`; expects successful process launch; checks breakpoint stop reason.
