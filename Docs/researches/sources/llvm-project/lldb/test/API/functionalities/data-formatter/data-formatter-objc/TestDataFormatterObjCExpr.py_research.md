# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc/TestDataFormatterObjCExpr.py

## Purpose
- This file contains the LLDB Python API test logic for Objective-C/CoreFoundation data formatter behavior in `data-formatter-objc`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `ObjCDataFormatterExpr` (bases: ObjCDataFormatterTestCase).
- Methods under test/support: `ObjCDataFormatterExpr.test_expr_with_run_command`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`, `ObjCDataFormatterTestCase import ObjCDataFormatterTestCase`.
- Key LLDB APIs/helpers referenced: `lldb.SBFileSpec`; `lldbutil.run_to_source_breakpoint`.
- Command surfaces covered: type summary add/list/delete/clear, type format add/clear, settings changes, thread stop/list checks.
- Representative command/assertion strings: `settings set target.prefer-dynamic-value no-dynamic-values`; `type format clear`; `type summary clear`; `type synth clear`; `thread list`; `expr -d run -- label1`; `expr -d run -- @"Hello for long enough to avoid short string types"`; `expr -d run --object-description -- @"Hello for long enough to avoid short string types"`.

## Control Flow
- Test entry points are `test_expr_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`); local Objective-C data formatter base test class.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- process-state completion depends on host platform process discovery and signal names.
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures; uses `lldbutil.run_to_source_breakpoint`; checks breakpoint stop reason.
