# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/builtin-formats/TestBuiltinFormats.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `builtin-formats`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `TestCase` (bases: TestBase).
- Methods under test/support: `TestCase.getFormatted`, `TestCase.testAllPlatforms`, `TestCase.test`, `TestCase.test_pointer`, `TestCase.test_instruction`.
- LLDB-facing imports: `lldb`, `lldbsuite.test import lldbutil`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`.
- Key LLDB APIs/helpers referenced: `lldb.SBCommandReturnObject`, `lldb.SBFileSpec`; `lldbutil.run_to_source_breakpoint`.
- Representative command/assertion strings: `expr --format invalid_format_string -- 1`.

## Control Flow
- Test entry points are `testAllPlatforms`, `test`, `test_pointer`, `test_instruction`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`).

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/builtin-formats`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- platform/decorator skips mean behavior may only run on a subset of configurations.
- Objective-C formatter output can vary by OS/Foundation implementation.

## test/build signals
- calls `self.build()` to compile local fixtures; uses `lldbutil.run_to_source_breakpoint`.
