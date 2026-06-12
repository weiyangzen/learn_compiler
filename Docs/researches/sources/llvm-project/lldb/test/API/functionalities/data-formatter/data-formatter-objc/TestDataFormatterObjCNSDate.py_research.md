# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc/TestDataFormatterObjCNSDate.py

## Purpose
- This file contains the LLDB Python API test logic for Objective-C/CoreFoundation data formatter behavior in `data-formatter-objc`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `ObjCDataFormatterNSDate` (bases: ObjCDataFormatterTestCase).
- Methods under test/support: `ObjCDataFormatterNSDate.test_nsdate_with_run_command`, `ObjCDataFormatterNSDate.test_timezone_with_run_command`, `ObjCDataFormatterNSDate.nsdate_data_formatter_commands`, `ObjCDataFormatterNSDate.timezone_data_formatter_commands`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`, `ObjCDataFormatterTestCase import ObjCDataFormatterTestCase`, `datetime`.
- Command surfaces covered: frame variable display checks.
- Representative command/assertion strings: `frame variable date1 date2`; `frame variable date3`; `frame variable date4`; `frame variable date5`; `frame variable date1_abs date2_abs`; `frame variable date3_abs`; `frame variable date4_abs`; `frame variable date5_abs`.

## Control Flow
- Test entry points are `test_nsdate_with_run_command`, `test_timezone_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`); local Objective-C data formatter base test class.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- platform/decorator skips mean behavior may only run on a subset of configurations.
- Objective-C formatter output can vary by OS/Foundation implementation.

## test/build signals
- asserts SB expression summaries through `expect_expr`.
