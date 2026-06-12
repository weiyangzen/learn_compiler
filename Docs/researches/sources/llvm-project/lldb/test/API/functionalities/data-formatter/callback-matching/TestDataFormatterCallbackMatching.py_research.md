# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/callback-matching/TestDataFormatterCallbackMatching.py

## Purpose
- This file contains the LLDB Python API test logic for LLDB data formatter behavior in `callback-matching`.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `PythonSynthDataFormatterTestCase` (bases: TestBase).
- Methods under test/support: `PythonSynthDataFormatterTestCase.setUp`, `PythonSynthDataFormatterTestCase.test_callback_matchers_api_registration`, `PythonSynthDataFormatterTestCase.test_callback_matchers_cli_registration`.
- LLDB-facing imports: `lldb`, `lldbsuite.test.decorators import *`, `lldbsuite.test.lldbtest import *`, `lldbsuite.test import lldbutil`.
- Key LLDB APIs/helpers referenced: `lldb.SBFileSpec`, `lldb.debugger`; `lldbutil.run_to_line_breakpoint`.
- Command surfaces covered: type summary add/list/delete/clear, frame variable display checks, settings changes, command script import/add checks.
- Representative command/assertion strings: `settings set target.check-vo-ownership 0`; `command script import --allow-reload ./formatters_with_callback.py`; `type summary add -e -s 'hello from callback summary' --recognizer-function formatters_with_callback.derives_from_base`; `type synth add -l formatters_with_callback.SynthProvider --recognizer-function formatters_with_callback.derives_from_bas`; `frame variable derived`; `frame variable base`; `frame variable nd`.

## Control Flow
- Test entry points are `test_callback_matchers_api_registration`, `test_callback_matchers_cli_registration`.
- Typical flow is `self.build()` or `file a.out`, set a source/name breakpoint, run or continue the process, then assert LLDB command output with `expect`/`expect_expr` or completion helpers.
- Shared setup/helper flow appears in `setUp`.

## Dependencies
- LLDB Python module and SB API; LLDB test harness (`TestBase`, decorators, `lldbutil`); local formatter/provider Python modules.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/callback-matching`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated through the LLDB test runner as a `TestBase`-derived test module or shared base class.

## Risks
- process-state completion depends on host platform process discovery and signal names.
- Objective-C formatter output can vary by OS/Foundation implementation.
- formatter state must be cleaned up to avoid leaking categories/summaries across tests.

## test/build signals
- calls `self.build()` to compile local fixtures.
