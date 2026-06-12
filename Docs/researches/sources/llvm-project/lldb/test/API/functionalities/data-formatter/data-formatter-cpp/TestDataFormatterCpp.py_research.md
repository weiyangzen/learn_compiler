# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-cpp/TestDataFormatterCpp.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `data-formatter-cpp`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `CppDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `CppDataFormatterTestCase.setUp`, `CppDataFormatterTestCase.test_with_run_command`, `CppDataFormatterTestCase.test_mem_func_ptr_formats`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`.
- Key LLDB APIs/helpers referenced: `lldb.SBFileSpec`; `lldbutil.run_break_set_by_file_and_line`, `lldbutil.run_to_source_breakpoint`.
- Command surfaces covered: type summary add/list/delete/clear, type format add/clear, frame variable display checks, expression display checks, thread stop/list checks.
- Representative command/assertion strings: `file`; `run`; `type format clear`; `type summary clear`; `type format add -C yes -f x Speed BitField`; `type format add -C no -f c RealNumber`; `type format add -C no -f x Type2`; `type format add -C yes -f c Type1`.

## Control Flow
- Test entry points are `test_with_run_command`, `test_mem_func_ptr_formats`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`).

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-cpp`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- platform/decorator skips mean behavior may only run on a subset of configurations.
- regex formatter/completion expectations can be sensitive to type spelling changes.
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures; uses `lldbutil.run_to_source_breakpoint`; launches the target with `run`; expects successful process launch; checks breakpoint stop reason.
