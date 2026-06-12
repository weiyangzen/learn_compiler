# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc/TestDataFormatterObjCNSError.py

## Purpose
- This file contains the LLDB Python API test logic for Objective-C/CoreFoundation data formatter behavior in `data-formatter-objc`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `ObjCDataFormatterNSError` (bases: ObjCDataFormatterTestCase).
- Methods under test/support: `ObjCDataFormatterNSError.test_nserror_with_run_command`, `ObjCDataFormatterNSError.test_nserror_with_run_command_no_const`, `ObjCDataFormatterNSError.nserror_data_formatter_commands`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`, `ObjCDataFormatterTestCase import ObjCDataFormatterTestCase`.
- Command surfaces covered: frame variable display checks.
- Representative command/assertion strings: `frame variable nserror`; `frame variable nserrorptr`; `frame variable nserror->_userInfo`; `frame variable nserror->_userInfo --ptr-depth 1 -d run-target`.

## Control Flow
- Test entry points are `test_nserror_with_run_command`, `test_nserror_with_run_command_no_const`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`); local Objective-C data formatter base test class.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- platform/decorator skips mean behavior may only run on a subset of configurations.
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- No direct build/test runner signal beyond being imported by an adjacent test..
