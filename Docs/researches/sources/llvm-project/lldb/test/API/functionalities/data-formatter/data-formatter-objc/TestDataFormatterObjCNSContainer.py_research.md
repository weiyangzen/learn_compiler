# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc/TestDataFormatterObjCNSContainer.py

## Purpose
- This file contains the LLDB Python API test logic for Objective-C/CoreFoundation data formatter behavior in `data-formatter-objc`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `ObjCDataFormatterNSContainer` (bases: ObjCDataFormatterTestCase).
- Methods under test/support: `ObjCDataFormatterNSContainer.test_nscontainers_with_run_command`, `ObjCDataFormatterNSContainer.nscontainers_data_formatter_commands`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`, `ObjCDataFormatterTestCase import ObjCDataFormatterTestCase`.
- Command surfaces covered: frame variable display checks, settings changes.
- Representative command/assertion strings: `settings set target.prefer-dynamic-value no-dynamic-values`; `frame var -d run-target copyDictionary[10]`; `frame variable -d run-target *nscfDictionary`; `frame variable -d run-target *cfDictionaryRef`; `frame var nscfSet cfSetRef`; `frame variable -d run-target *nscfSet`; `frame variable -d run-target *cfSetRef`; `frame variable iset1 iset2 imset`.

## Control Flow
- Test entry points are `test_nscontainers_with_run_command`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`); local Objective-C data formatter base test class.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- Objective-C formatter output can vary by OS/Foundation implementation.

## test/build signals
- No direct build/test runner signal beyond being imported by an adjacent test..
